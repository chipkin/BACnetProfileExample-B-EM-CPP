# BACnet B-EM (Elevator Monitor) - C++ example

A tutorial example showing how to implement the BACnet **B-EM (Elevator
Monitor)** device profile, in C++, using the
[CAS BACnet Stack](https://store.chipkin.com/services/stacks/bacnet-stack). It
watches a lift car - a [simulated](#what-is-simulated) one, moving floor to
floor - and presents it over BACnet: **ReadProperty / ReadPropertyMultiple**,
**SubscribeCOV** and **SubscribeCOVPropertyMultiple** (a monitor hears the car
move), **intrinsic alarms** (an EventNotification when a passenger presses the
car's alarm button, and a fault notification when a car door fails to close),
**AcknowledgeAlarm**, **GetEventInformation** and
**DeviceCommunicationControl**. It is **read-only**, but for one property: this
device accepts **no WritePropertyMultiple, Schedule, ReinitializeDevice or
TimeSynchronization of any kind**, and WriteProperty only for Notification Class
1's `Recipient_List`, so a commissioning tool can choose who hears the alarms.

**[Download a prebuilt binary](https://github.com/chipkin/BACnetProfileExample-B-EM-CPP/releases)**
(Windows and Linux x64) - or build it yourself, see [Build](#build) below.

- **[TUTORIAL.md](TUTORIAL.md)** - how to extend this example and how to review
  it for conformance. Read it when you start turning this into your own device.
- **[docs/PICS.md](docs/PICS.md)** - the Protocol Implementation Conformance
  Statement: every object, every property, and who answers it.

> **Versions:** this document describes **example v1.4.0**, built and verified
> against **CAS BACnet Stack 6.4.0** (`6.x` @ `1cafa459b`), at
> **Protocol_Revision 30**, with the vendored `common/` helper at **v3.7.0**.
> Running the example prints all three - if what it prints disagrees with this
> line, trust the program and check `CHANGELOG.md`.

## What is the B-EM (Elevator Monitor) profile?

**B-EM**, defined in Annex L.13.3 of ANSI/ASHRAE 135-2024: "A B-EM device
performs monitoring of an elevator control system." It reports what an
elevator installation - lifts, escalators, the group that coordinates them - is
doing, with COV and alarms, and accepts no command. An
[Elevator Controller (B-EC)](https://bacnetstack.com/documentation/profiles/b-ec/)
is the profile that also accepts landing calls and writes.

This example monitors a lift car as it moves, reports a car fault and a
passenger alarm to an operator workstation, and the [Wire Tests](#wire-tests)
prove it against a Python workstation - each check shown to fail with its
feature removed.

More: [the B-EM profile](https://bacnetstack.com/documentation/profiles/b-em/) on
bacnetstack.com, and [all the profiles](https://bacnetstack.com/profiles/).

## The device this example creates

```
Device 389015  "Chipkin Example B-EM"   (Vendor 389 - Chipkin Automation Systems)
    ├── Analog Input  1            "Bronze"      read-only sensor (REAL, deg C); COV on 2 properties
    ├── Binary Input  1            "Emerald"     read-only sensor (active/inactive)
    ├── Multi-State Input 1        "Hot Pink"    read-only sensor (state 1..3)
    ├── Network Port 1             "Vermilion"   the BACnet/IP port (required)
    ├── Elevator Group 1           "Maroon"      groups Mauve
    ├── Lift 1                     "Mauve"       the simulated car: position, direction, door; CHANGE_OF_STATE on Passenger_Alarm, FAULT_LISTED on Fault_Signals
    ├── Escalator 1                "Mint"        not grouped (escalators aren't lifts)
    ├── Positive Integer Value 1   "Turquoise"   Maroon's Machine_Room_ID target (added before Maroon)
    └── Notification Class 1       "Crimson"     routes Mauve's alarm and fault events
```

Object names follow the series' colour convention (Device is always
"Chipkin Example B-EM"). Every required property of every object, and who answers it, is in
[docs/PICS.md](docs/PICS.md).

## The scenario: an operator watches a lift car

What a B-EM is for, in one sentence: **it lets a building's operator watch the
elevators.** Here the client is an operator workstation - any BACnet client: a
BMS front end, CAS BACnet Explorer, or the Python workstation in
[`tests/`](tests/README.md). It never commands anything:

1. It subscribes, with one **SubscribeCOVPropertyMultiple**, to Lift 1
   "Mauve"'s `Car_Position`, `Car_Moving_Direction` and `Car_Door_Status`.
2. A passenger presses 5 in the car. `Registered_Car_Call` lists 5. The car
   locks its door (`Car_Door_Status` `SAFETY_LOCKED`), goes `UP`, and the
   workstation hears `Car_Position` 2, 3, 4, 5 - one floor at a time, at the
   car's speed. At 5 it stops: `STOPPED`, then the door `OPENING`, `OPENED`,
   `CLOSING`, `CLOSED`, and the call leaves `Registered_Car_Call`. While the door
   is open, `Landing_Door_Status` shows floor 5's landing door open
   (cl. 12.59: "the status of a lift car door also reflects the status of the
   corresponding landing door"). The car never moves with its door open.
3. **When it fails - a door that fails to close.** Something blocks the
   doorway: the closing door re-opens, again and again. After three tries the
   car raises **`DOOR_CLOSING_FAULT`** in `Fault_Signals` (cl. 12.59.32: "A door
   is failing to close") and stays where it is - its calls stay registered, not
   served. The Lift's FAULT_LISTED fault algorithm (cl. 12.59: "For
   reliability-evaluation, the FAULT_LISTED fault algorithm can be applied")
   takes `Reliability` to `FAULTS_LISTED`, `Event_State` to `FAULT` and
   `Status_Flags` FAULT, and the workstation receives a **to-fault
   EventNotification** (event type CHANGE_OF_RELIABILITY, cl. 13.2.5.3). Clear
   the doorway: the door closes, the fault clears with a to-normal
   notification, and the car goes on.
4. **The passenger alarm.** A passenger presses the alarm button: the Lift's
   CHANGE_OF_STATE algorithm on `Passenger_Alarm` (cl. 12.59) sends a to-offnormal
   **alarm**; GetEventInformation lists it; the operator acknowledges it with
   AcknowledgeAlarm. Released, it returns to normal.
5. Everything the workstation might try to change - `Car_Position`,
   `Passenger_Alarm`, `Out_Of_Service`, any write at all - is refused
   (write-access-denied), except one: Notification Class 1's `Recipient_List`,
   which a commissioning tool may write to choose who hears the alarms. A
   monitor presents, it does not accept modifications of the installation.

Every step is printed on the console as it happens (`Simulation: car at floor
3, up`, `Fault_Signals = { DOOR_CLOSING_FAULT }`, ...), and every one is a
[Wire Test](#wire-tests).

### What is simulated

None of the simulation is BACnet code:

- **The lift car** behind Lift 1 (`Mauve`), `simulation/ElevatorCar.cpp`. A
  real B-EM reads its car from the elevator controller over that controller's
  own bus; this example has no elevator, so a small model stands in. It serves
  floors 1-8, moves one floor every 2 s, opens its door for 1 s, holds it 2 s,
  closes it for 1 s, and runs its stops collectively (onward while there is a
  stop ahead, then back). Simulated passengers keep it busy - after 3 s idle
  someone presses the next floor of a fixed tour. Replace it with the interface
  to your elevator controller (`main.cpp` section 5).
- **The passenger alarm button** in the car, pressed (or released) with the `s`
  key.

The BACnet behaviour around them is real: the Lift's properties are read from
the car, every change goes to the stack with `BACnetStack_UpdateValue` (which
drives COV and both event algorithms), and the notifications go to
Notification Class 1's recipients.

The Wire Tests reach into the simulation through a **test-only control
channel** (`simulation/SimulationControl.cpp`): a loopback-only UDP socket, off
unless `BEM_SIMULATION_CONTROL_PORT` names a port. It presses buttons in the
car (`call 5`, `alarm on`), blocks the doorway (`obstruct on`), stops the
simulated passengers and speeds the car up for a test. A second test-only
variable, `BEM_TEST_EVENT_RECIPIENT_PORT`, adds the test's workstation
(127.0.0.1) to Notification Class 1 as a confirmed recipient from start-up
(`Recipient_List` is also writable over BACnet; see
`tests/recipient_list_test.py`). Neither is a command-line option, and neither
changes anything a BACnet client can reach.

### COV on several properties (DS-COVM-B)

**Analog Input 1 "Bronze"** has both its `Present_Value` AND `Status_Flags`
marked subscribable (`BACnetStack_SetPropertySubscribable`), on top of the
device-wide `BACnetStack_SetCOVMultipleSettings` table-capacity call. A client's
**one** SubscribeCOVPropertyMultiple request naming both properties of Bronze
gets **one multi-property notification** whenever Bronze's value changes -
nudge it with the up/down keys and watch. A plain SubscribeCOV on Bronze still
works too (DS-COV-B): `SetPropertySubscribable` is not required for a standard
object type's `Present_Value`, only for a second property or COVProperty on any
property. Bronze's `COV_Increment` is 1.0 (deg C), so each 1.1 nudge notifies;
clause 12.2 requires it on an Analog Input that supports COV reporting.

Lift 1 "Mauve"'s `Car_Position`, `Car_Moving_Direction` and `Car_Door_Status`
are subscribable the same way, so a monitoring client can follow the car with
one SubscribeCOVPropertyMultiple (see [the scenario](#the-scenario-an-operator-watches-a-lift-car)).

More: [DS-COVM-B](https://bacnetstack.com/documentation/bibbs/ds-covm-b/) and
[COV, alarms and trends](https://bacnetstack.com/documentation/using-the-stack/cov-alarms-trends/)
on bacnetstack.com.

### The elevator objects

**Elevator Group 1 "Maroon"** groups **Lift 1 "Mauve"** (`isGroupOfLifts =
true`); **Escalator 1 "Mint"** is not a Lift, so it is added with the spec's
"no reference" sentinel instead of belonging to Maroon. Adding Maroon also
requires **Positive Integer Value 1 "Turquoise"**, the object Maroon's
`Machine_Room_ID` names, to exist first: `BACnetStack_AddElevatorGroupObject`
fails if it does not. The stack's own doc comment on that call says it creates
the object when it is missing; it does not, so this example adds Turquoise
explicitly, before Maroon.

The stack stores only a handful of each elevator object's properties
(`Object_Identifier`, `Group_ID`, `Installation_ID`, `Group_Members`, ...);
everything else - including several properties this profile treats as
required - comes from four callbacks this example registers, each paging
through a list- or array-shaped property one element at a time. See
[TUTORIAL.md](TUTORIAL.md#who-serves-what-lift-1-mauve) for the full
served-by breakdown.

A **fifth** elevator callback exists in the stack -
`RegisterCallbackSetElevatorGroupLandingCallControl`, which would accept a
client's landing-call *command* - and this example **deliberately does not
register it**. Maroon also has **no `Landing_Call_Control` property at all**:
135-2024 cl. 12.58.10 says of it "If it is present, it shall be writable", so a
read-only monitor leaves it out (`supportLandingCallStatus` is `false`, and
only the read-only `Landing_Calls` list is enabled). That is part of how this
device guarantees it accepts no command of any kind.

More: [object types](https://bacnetstack.com/documentation/objects/) and
[property callbacks](https://bacnetstack.com/documentation/api-reference/property-callbacks/)
on bacnetstack.com.

### Alarms (AE-N-I-B, AE-ACK-B, AE-INFO-B)

**Lift 1 "Mauve"** arms both algorithms 135-2024 cl. 12.59 names for a Lift,
each reporting to **Notification Class 1 "Crimson"**'s recipients:

- an intrinsic **CHANGE_OF_STATE** algorithm on `Passenger_Alarm` ("Lift
  objects that support intrinsic reporting shall apply the CHANGE_OF_STATE
  event algorithm on the Passenger_Alarm property. The pAlarmValues parameter
  shall contain the value TRUE"): a to-offnormal ALARM, priority 100, ack
  required;
- the **FAULT_LISTED** fault algorithm on `Fault_Signals` ("For
  reliability-evaluation, the FAULT_LISTED fault algorithm can be applied"):
  any active lift fault takes `Reliability` to `FAULTS_LISTED` and the Lift to
  `FAULT`, notified with event type CHANGE_OF_RELIABILITY, priority 50.

`Passenger_Alarm` reflects a physical alarm button in the car - no API in this
stack makes it writable, and this device accepts no write to the installation. In this
example the button is the `s` key (or the test-only control channel), and
`Fault_Signals` comes from the simulated car's own fault detection. Both call
`BACnetStack_UpdateValue`, and the stack's algorithms decide whether to fire.
Crimson's default recipient is the local subnet broadcast, unconfirmed; its
`Recipient_List` is writable, so a commissioning tool can replace it;
`Number_Of_APDU_Retries` is 3, so a confirmed notification to a recipient that
missed it is sent again.

More: [COV, alarms and trends](https://bacnetstack.com/documentation/using-the-stack/cov-alarms-trends/)
and [DeviceCommunicationControl](https://bacnetstack.com/documentation/using-the-stack/device-communication-control/)
on bacnetstack.com.

## What this example supports

The example implements every BIBB the B-EM profile requires (the Annex L.13
table), and nothing beyond it.

### BIBBs (BACnet Interoperability Building Blocks)

| BIBB | Description | Supported |
|------|-------------|:---------:|
| [DS-RP-B](https://bacnetstack.com/documentation/bibbs/ds-rp-b/) | Data Sharing - ReadProperty - B | ✅ |
| [DS-RPM-B](https://bacnetstack.com/documentation/bibbs/ds-rpm-b/) | Data Sharing - ReadPropertyMultiple - B | ✅ |
| [DS-COV-B](https://bacnetstack.com/documentation/bibbs/ds-cov-b/) | Data Sharing - COV - B | ✅ |
| [DS-COVM-B](https://bacnetstack.com/documentation/bibbs/ds-covm-b/) | Data Sharing - COV-Property-Multiple - B | ✅ |
| [AE-N-I-B](https://bacnetstack.com/documentation/bibbs/ae-n-i-b/) | Alarm and Event - Notification Internal - B | ✅ (intrinsic ChangeOfState on the Lift's Passenger_Alarm) |
| [AE-ACK-B](https://bacnetstack.com/documentation/bibbs/ae-ack-b/) | Alarm and Event - ACK - B | ✅ |
| [AE-INFO-B](https://bacnetstack.com/documentation/bibbs/ae-info-b/) | Alarm and Event - Information - B | ✅ |
| [DM-DCC-B](https://bacnetstack.com/documentation/bibbs/dm-dcc-b/) | Device Management - Device Communication Control - B | ✅ |
| [DM-DDB-B](https://bacnetstack.com/documentation/bibbs/dm-ddb-b/) | Device Management - Dynamic Device Binding - B | ✅ (answer only) |
| [DM-DOB-B](https://bacnetstack.com/documentation/bibbs/dm-dob-b/) | Device Management - Dynamic Object Binding - B | ✅ |

No WriteProperty, WritePropertyMultiple, Schedule, ReinitializeDevice or
TimeSynchronization BIBB is in this profile, and **none is implemented** - a
B-EM is deliberately read-only. The one exception is commissioning: WriteProperty
is executed for Notification Class 1's `Recipient_List` alone. That is not the
DS-WP-B BIBB, which would let a client write the device's data and which the
B-EM profile does not require; but because the WriteProperty service is
executed, the Device's `Protocol_Services_Supported` lists it. See
[docs/PICS.md](docs/PICS.md) for the full statement, including which services
are explicitly *not* enabled.

### Services (executed / B-side)

| Service | Notes |
|---------|-------|
| ReadProperty, ReadPropertyMultiple | Responds to property reads (DS-RP-B, DS-RPM-B). |
| WriteProperty | Notification Class 1's `Recipient_List` only (commissioning the alarm recipients); any other write is refused. |
| SubscribeCOV, SubscribeCOVPropertyMultiple | Plain COV plus multi-property COV (DS-COV-B, DS-COVM-B - see [COV on several properties](#cov-on-several-properties-ds-covm-b)). |
| Who-Is / I-Am, Who-Has / I-Have | Answers discovery requests (DM-DDB-B, DM-DOB-B). This device does not initiate its own Who-Is on start-up (no DM-DDB-A), but it does send an I-Am. |
| DeviceCommunicationControl | Accepts enable / disable-initiation, with an optional password (DM-DCC-B). |
| AcknowledgeAlarm, GetEventInformation | Accepts alarm acknowledgement and answers event-status queries (AE-ACK-B, AE-INFO-B). |
| (Unconfirmed/Confirmed)EventNotification | Sent when the Lift's intrinsic ChangeOfState algorithm fires (AE-N-I-B). |

### Object types

| Object type | Instance | Name |
|-------------|:--------:|------|
| Device | 389015 | Chipkin Example B-EM |
| Analog Input | 1 | Bronze |
| Binary Input | 1 | Emerald |
| Multi-State Input | 1 | Hot Pink |
| Network Port | 1 | Vermilion |
| Elevator Group | 1 | Maroon |
| Lift | 1 | Mauve |
| Escalator | 1 | Mint |
| Positive Integer Value | 1 | Turquoise |
| Notification Class | 1 | Crimson |

Every required property of every object, and who answers it, is in
[docs/PICS.md](docs/PICS.md). More: [object types](https://bacnetstack.com/documentation/objects/)
on bacnetstack.com.

## Requires the CAS BACnet Stack (licensed product)

This example **builds against the CAS BACnet Stack, which is a commercial Chipkin
product** - it is not free or open source, and there is no public/trial build.
The stack is referenced here as the **private** git submodule
`submodules/cas-bacnet-stack`; you can only fetch and build it once you have a CAS
BACnet Stack license and access to that repository.

**To get the CAS BACnet Stack (and access to build this example), contact
Chipkin:** <https://store.chipkin.com/services/stacks/bacnet-stack> or
sales@chipkin.com.

You do not need a stack licence to *read* this example, or to run a
[prebuilt release binary](https://github.com/chipkin/BACnetProfileExample-B-EM-CPP/releases).
The licence is what lets you *build* it - that is the part the stack submodule
gates.

## What's in this repository

This is a **self-contained** project. It ships:

- `main.cpp` - the example device.
- `simulation/` - the simulated lift car, and the test-only control channel the
  Wire Tests drive it with.
- `common/` - the shared helper (UDP, callbacks, CLI, keyboard) vendored in.
- `CMakeLists.txt` - the build, the same on Windows, Linux, and macOS.
- `docs/PICS.md` - the conformance statement.
- `docs/objects.json` - source for `docs/PICS.md`'s generated object tables.
- `TODO.md` - the known gaps, and open work.
- `tests/` - the [Wire Tests](#wire-tests), and `wiretest/`, the shared Python
  harness they are written against (vendored, like `common/`).
- `submodules/cas-bacnet-stack/` - the **CAS BACnet Stack as a git submodule**
  (private; requires a license - see above). Its sources are compiled into the
  executable, so there is no library or DLL to build, ship, or install.

## Prerequisites

- A C++17 compiler (MSVC, GCC, or Clang).
- CMake >= 3.15.
- Git (to fetch the stack submodule).

### Windows

- **C++ compiler** - install
  [Visual Studio Community](https://visualstudio.microsoft.com/downloads/)
  (free) and select the **"Desktop development with C++"** workload.
- **CMake** - from <https://cmake.org/download/>, or `winget install Kitware.CMake`.

### Linux / macOS

- Debian/Ubuntu: `sudo apt install build-essential cmake git`
- macOS: `xcode-select --install` and `brew install cmake`

## Build

CMake only, and the same two commands on every platform:

```bash
git clone --recursive https://github.com/chipkin/BACnetProfileExample-B-EM-CPP.git
cd BACnetProfileExample-B-EM-CPP

cmake -B build -S .
cmake --build build --config Release
```

Already cloned without `--recursive`? Run `git submodule update --init --recursive`
first - the build needs the stack submodule.

> **The first build takes a few minutes** - it compiles the entire CAS BACnet
> Stack (~600 source files) into the executable. Rebuilds after that are
> incremental and take seconds.

If your CAS BACnet Stack lives somewhere other than the bundled submodule, point
CMake at it: `cmake -B build -S . -D CAS_STACK_DIR=/path/to/cas-bacnet-stack`.

More: [Building the examples](https://bacnetstack.com/documentation/getting-started/building-the-examples/)
and [stack presets](https://bacnetstack.com/documentation/configuration/presets/)
on bacnetstack.com. This example builds with the stack's default options. For a
smaller build, the `STACK_OPTION_PROFILE_B_EM` preset turns on the services
B-EM requires and the Elevator Group, Lift, Escalator, Positive Integer Value
and Notification Class object types; choose its other object types (Analog,
Binary and Multi-State Input, Network Port) yourself.

## Run

```bash
# Linux / macOS
./build/BACnetExampleBEM

# Windows
.\build\Release\BACnetExampleBEM.exe
```

Expected output:

```
BACnet B-EM (Elevator Monitor) Example - C++ v1.4.0
CAS BACnet Stack version: 6.4.0.0
Common helper (common/) version: 3.7.0
FYI: Listening for BACnet/IP on UDP port 47808 (Network Port 1).
TX 21 bytes to 192.168.3.255:47808 (broadcast) (Network Port 1)
FYI: Device 389015 ("Chipkin Example B-EM") ready. Vendor ID 389. Read-only monitor - the only write accepted is Notification Class 1's Recipient_List. Press 'h' for help.
```

The `TX` line is the start-up I-Am the device broadcasts to announce itself -
this profile requires only DM-DDB-B (answer Who-Is), but this example sends
one anyway on start-up, exactly as every example in the series does. It goes
to the **local subnet broadcast** address (here `192.168.3.255`, computed from
the Network Port's interface), not the global `255.255.255.255`. As clients
talk to the device you'll see `RX ... bytes from ...` and `TX ... bytes to ...`
lines showing the traffic, and a `Simulation:` line for every floor the car
reaches.

The device listens on UDP **47808** (BACnet/IP). Allow that port through your
firewall. To use a different port, pass `--port` (see below).

> **A one-time red `Error:` line about a UUID at start-up is expected and is
> not your bug** - it is the stack's own debug logging: a BACnet/SC datalink
> this IP-only example never configures starts anyway and logs it once.
> [TUTORIAL.md](TUTORIAL.md#troubleshooting) explains it. More: [Troubleshooting](https://bacnetstack.com/documentation/getting-started/troubleshooting/)
> and [debug logging](https://bacnetstack.com/documentation/using-the-stack/debug-logging/)
> on bacnetstack.com.

### Command-line options

| Option | Default | Meaning |
|--------|---------|---------|
| `--port <n>` | `47808` | UDP port to listen on (BACnet/IP). |
| `--deviceID <n>` | `389015` | The device's BACnet instance number (BACnet requires this to be configurable). |
| `--dcc-password <string>` | `""` (none) | The password DeviceCommunicationControl requires. Empty accepts any request. It crosses the wire in plaintext: a guard against accidents, not security. |
| `--deviceName <text>` | `Chipkin Example B-EM` | The Device object's `Object_Name`, 1..255 bytes, no control characters. It must be unique across the BACnet internetwork, so give every unit its own (BACnet requires it to be configurable, like the instance). An invalid value prints a warning and keeps the default. |
| `--xml` | off | Print every received and sent BACnet message as an indented XML block instead of a one-line summary (very verbose; for protocol debugging). |
| `--help`, `-h` | - | Show usage and exit. |
| `--version` | - | Print the example, stack, and `common/` helper versions, then exit. |

### Interactive commands

While the example runs, these keys are available:

| Key | Action |
|-----|--------|
| `h` | Show the version information and this command list. |
| `q` | Quit. |
| up arrow | Increase Analog Input 1 (`Bronze`) by 1.1 (also feeds its COV subscribers). |
| down arrow | Decrease Analog Input 1 (`Bronze`) by 1.1. |
| `s` | Press (or release) the simulated car's passenger alarm button. |

There is no other key - the one writable property, `Recipient_List`, is written
over BACnet. The car moves by itself (simulated passengers); the console prints
every floor and fault.

## Verify

Use a BACnet client such as the
[**CAS BACnet Explorer**](https://store.chipkin.com/products/tools/cas-bacnet-explorer):

1. **Discover** - Who-Is -> I-Am from `389015` (vendor `389`).
2. **Object model** - ten objects including the Elevator Group "Maroon", Lift
   "Mauve", Escalator "Mint", Positive Integer Value "Turquoise" and
   Notification Class "Crimson". `Object_List` lists them all;
   `Protocol_Revision` is `30`.
3. **Confirm the only write is the alarm recipients** - WriteProperty to any
   property of any object is refused with write-access-denied, except
   Notification Class 1's `Recipient_List` (a written list lasts until the
   example restarts). WritePropertyMultiple is rejected as an unsupported
   service.
4. **COV on two properties** - SubscribeCOVPropertyMultiple naming Analog
   Input 1 (Bronze)'s `Present_Value` AND `Status_Flags`; nudge the value
   (up/down keys) and confirm **one** notification carries both. Confirm a
   plain SubscribeCOV on Bronze also works.
5. **The elevator objects** - ReadProperty every required property of
   Maroon/Mauve/Mint; confirm `Group_Members` on Maroon lists Mauve; watch
   Mauve's `Car_Position` change as the simulated passengers ride (or subscribe
   to it), with `Registered_Car_Call` naming the floor the car is heading for.
6. **Alarming** - press `s`; confirm Mauve's `Event_State` goes OFFNORMAL and an
   EventNotification arrives, then press `s` again for the return to normal.
   AcknowledgeAlarm and GetEventInformation both respond. (The door fault needs
   the test-only control channel - see [Wire Tests](#wire-tests).)
7. **Device management** - DeviceCommunicationControl `disable-initiation` /
   `enable` is accepted.

For a property-by-property review against the conformance statement, see
[TUTORIAL.md](TUTORIAL.md).

## Wire Tests

The **Wire Tests** are the checks above, automated: Python scripts that start the
example and act as a BACnet client - an operator workstation that is also
Crimson's event recipient, and a COV subscriber - talking to it over BACnet/IP
(UDP) from outside, as a real workstation would; the test plays the car's
passengers through the simulation's control channel. Python 3 standard library
only.

| Script | What it proves |
|---|---|
| `discovery_test.py` | Every object and every property it lists reads as a value. |
| `configuration_test.py` | `--deviceID`, `--deviceName`, `--help` and `--xml`. |
| `car_monitor_test.py` | **What a B-EM is for.** The workstation follows the car floor by floor (COV and RPM): door cycle, speed, car calls, landing doors. |
| `car_fault_test.py` | **When it fails:** an obstructed door -> `DOOR_CLOSING_FAULT`, FAULT_LISTED, to-fault / to-normal notifications; a faulted car serves no stops. |
| `passenger_alarm_test.py` | The passenger alarm reported, listed and acknowledged; acknowledging a non-alarm, and every write to the installation, refused. |
| `dcc_test.py` | DM-DCC-B. Started with `--dcc-password`: a wrong or missing password is refused with `password-failure`, the deprecated `disable` with `service-request-denied`; `disable-initiation` and `enable` with the right password are accepted, and the monitor keeps answering reads and Who-Is. Started without it, no password is needed. |
| `recipient_list_test.py` | Commissioning: Notification Class 1's `Recipient_List` written, read back, and used for the next alarm; the default restored; a wrong datatype refused. |

Run them all:

```bash
python3 tests/run_wire_tests.py --exe build/BACnetExampleBEM              # Linux/macOS
python tests\run_wire_tests.py --exe build\Release\BACnetExampleBEM.exe   # Windows
```

It ends with `ALL WIRE TESTS PASSED` (exit 0), in about a minute. Ports: `--port`
(default 47832) and `--port + 1` for the control channel. CI runs it on Linux
after the smoke test. [tests/README.md](tests/README.md) says what each check
proves, and shows each check failing with its feature removed.

## The BACnet profile example series

<!-- PROFILE-TABLE:BEGIN (the same table is in every example repository: change them all together) -->
There is one example repository per standardized device profile in ASHRAE 135-2024 Annex L. An example marked ⛔ is blocked: the stack cannot yet perform that profile's function through its public API, and the example's README says what it does today. Pick the profile your device claims, then the language you build in. "Ask" means the example hasn't been built yet for that language - [contact Chipkin](https://store.chipkin.com/contact-us) if you need one.

### Controllers (Annex L.4)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-SS**](https://bacnetstack.com/documentation/profiles/b-ss/) Smart Sensor | [B-SS-CPP](https://github.com/chipkin/BACnetProfileExample-B-SS-CPP) | [B-SS-Node](https://github.com/chipkin/BACnetProfileExample-B-SS-Node) | [B-SS-CS](https://github.com/chipkin/BACnetProfileExample-B-SS-CS) | [B-SS-Rust](https://github.com/chipkin/BACnetProfileExample-B-SS-Rust) | [B-SS-Python](https://github.com/chipkin/BACnetProfileExample-B-SS-Python) | [B-SS-Go](https://github.com/chipkin/BACnetProfileExample-B-SS-Go) |
| [**B-SA**](https://bacnetstack.com/documentation/profiles/b-sa/) Smart Actuator | [B-SA-CPP](https://github.com/chipkin/BACnetProfileExample-B-SA-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ASC**](https://bacnetstack.com/documentation/profiles/b-asc/) Application Specific Controller | [B-ASC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ASC-CPP) | [B-ASC-Node](https://github.com/chipkin/BACnetProfileExample-B-ASC-Node) | [B-ASC-CS](https://github.com/chipkin/BACnetProfileExample-B-ASC-CS) | Ask | [B-ASC-Python](https://github.com/chipkin/BACnetProfileExample-B-ASC-Python) | Ask |
| [**B-AAC**](https://bacnetstack.com/documentation/profiles/b-aac/) Advanced Application Controller | [B-AAC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AAC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-BC**](https://bacnetstack.com/documentation/profiles/b-bc/) Building Controller | [B-BC-CPP](https://github.com/chipkin/BACnetProfileExample-B-BC-CPP) | Ask | [B-BC-CS](https://github.com/chipkin/BACnetProfileExample-B-BC-CS) | Ask | [B-BC-Python](https://github.com/chipkin/BACnetProfileExample-B-BC-Python) | Ask |

### Life safety controllers (Annex L.5)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LSC**](https://bacnetstack.com/documentation/profiles/b-lsc/) Life Safety Controller | [B-LSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-LSC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ALSC**](https://bacnetstack.com/documentation/profiles/b-alsc/) Advanced Life Safety Controller | [B-ALSC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ALSC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Access control controllers (Annex L.6)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-ACC**](https://bacnetstack.com/documentation/profiles/b-acc/) Access Control Controller | [B-ACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |
| [**B-AACC**](https://bacnetstack.com/documentation/profiles/b-aacc/) Advanced Access Control Controller | [B-AACC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AACC-CPP) ⛔ blocked on stack #2150, #2044 | Ask | Ask | Ask | Ask | Ask |

### Lighting controllers (Annex L.11)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-LD**](https://bacnetstack.com/documentation/profiles/b-ld/) Lighting Device | [B-LD-CPP](https://github.com/chipkin/BACnetProfileExample-B-LD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-LS**](https://bacnetstack.com/documentation/profiles/b-ls/) Lighting Supervisor | [B-LS-CPP](https://github.com/chipkin/BACnetProfileExample-B-LS-CPP) | Ask | Ask | Ask | Ask | Ask |

### Elevator controllers (Annex L.13)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-EM**](https://bacnetstack.com/documentation/profiles/b-em/) Elevator Monitor | [B-EM-CPP](https://github.com/chipkin/BACnetProfileExample-B-EM-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-EC**](https://bacnetstack.com/documentation/profiles/b-ec/) Elevator Controller | [B-EC-CPP](https://github.com/chipkin/BACnetProfileExample-B-EC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-AEC**](https://bacnetstack.com/documentation/profiles/b-aec/) Advanced Elevator Controller | [B-AEC-CPP](https://github.com/chipkin/BACnetProfileExample-B-AEC-CPP) | Ask | Ask | Ask | Ask | Ask |

### Authentication and authorization (Annex L.14)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-AS**](https://bacnetstack.com/documentation/profiles/b-as/) Authorization Server | [B-AS-CPP](https://github.com/chipkin/BACnetProfileExample-B-AS-CPP) ⛔ blocked on stack #2043 | Ask | Ask | Ask | Ask | Ask |

### Miscellaneous (Annex L.7, combinable with any one family)

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-BBMD**](https://bacnetstack.com/documentation/profiles/b-bbmd/) Broadcast Management Device | [B-BBMD-CPP](https://github.com/chipkin/BACnetProfileExample-B-BBMD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACDC**](https://bacnetstack.com/documentation/profiles/b-acdc/) Access Control Door Controller | [B-ACDC-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACDC-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-ACCR**](https://bacnetstack.com/documentation/profiles/b-accr/) Access Control Credential Reader | [B-ACCR-CPP](https://github.com/chipkin/BACnetProfileExample-B-ACCR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-RTR**](https://bacnetstack.com/documentation/profiles/b-rtr/) Router | [B-RTR-CPP](https://github.com/chipkin/BACnetProfileExample-B-RTR-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GW**](https://bacnetstack.com/documentation/profiles/b-gw/) Gateway | [B-GW-CPP](https://github.com/chipkin/BACnetProfileExample-B-GW-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-DAP**](https://bacnetstack.com/documentation/profiles/b-dap/) Device Address Proxy | [B-DAP-CPP](https://github.com/chipkin/BACnetProfileExample-B-DAP-CPP) ⛔ blocked on stack #2032 | Ask | Ask | Ask | Ask | Ask |
| [**B-SCHUB**](https://bacnetstack.com/documentation/profiles/b-schub/) BACnet/SC Hub | [B-SCHUB-CPP](https://github.com/chipkin/BACnetProfileExample-B-SCHUB-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-GENERAL**](https://bacnetstack.com/documentation/profiles/b-general/) General device (Annex L.8) | *(satisfied by every example above)* | — | — | — | — | — |

### Operator interfaces and workstations (Annex L.1–L.3, L.9–L.10, L.12)

Client-side profiles.

| Profile | C++ | Node.js | C# | Rust | Python | Go |
|---|---|---|---|---|---|---|
| [**B-OD**](https://bacnetstack.com/documentation/profiles/b-od/) Operator Display | [B-OD-CPP](https://github.com/chipkin/BACnetProfileExample-B-OD-CPP) | Ask | Ask | Ask | Ask | Ask |
| [**B-OWS**](https://bacnetstack.com/documentation/profiles/b-ows/) Operator Workstation | planned | — | — | — | — | — |
| [**B-AWS**](https://bacnetstack.com/documentation/profiles/b-aws/) Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-XAWS**](https://bacnetstack.com/documentation/profiles/b-xaws/) Extended Advanced Operator Workstation | planned | — | — | — | — | — |
| [**B-LSAP**](https://bacnetstack.com/documentation/profiles/b-lsap/) Life Safety Annunciator Panel | planned | — | — | — | — | — |
| [**B-LSWS**](https://bacnetstack.com/documentation/profiles/b-lsws/) Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ALSWS**](https://bacnetstack.com/documentation/profiles/b-alsws/) Advanced Life Safety Workstation | planned | — | — | — | — | — |
| [**B-ACSD**](https://bacnetstack.com/documentation/profiles/b-acsd/) Access Control Security Display | planned | — | — | — | — | — |
| [**B-ACWS**](https://bacnetstack.com/documentation/profiles/b-acws/) Access Control Workstation | planned | — | — | — | — | — |
| [**B-AACWS**](https://bacnetstack.com/documentation/profiles/b-aacws/) Advanced Access Control Workstation | planned | — | — | — | — | — |
| [**B-LOD**](https://bacnetstack.com/documentation/profiles/b-lod/) Lighting Operator Display | planned | — | — | — | — | — |
| [**B-ALWS**](https://bacnetstack.com/documentation/profiles/b-alws/) Advanced Lighting Workstation | planned | — | — | — | — | — |
| [**B-LCS**](https://bacnetstack.com/documentation/profiles/b-lcs/) Lighting Control Station | planned | — | — | — | — | — |
| [**B-ALCS**](https://bacnetstack.com/documentation/profiles/b-alcs/) Advanced Lighting Control Station | planned | — | — | — | — | — |
| [**B-ED**](https://bacnetstack.com/documentation/profiles/b-ed/) Elevator Display | planned | — | — | — | — | — |
| [**B-EWS**](https://bacnetstack.com/documentation/profiles/b-ews/) Elevator Workstation | planned | — | — | — | — | — |
| [**B-AEWS**](https://bacnetstack.com/documentation/profiles/b-aews/) Advanced Elevator Workstation | planned | — | — | — | — | — |

⛔ = Blocked Example (blocked on the named stack gap). "Ask" = not yet built for that language; contact Chipkin if you need it. Profile definitions: ANSI/ASHRAE 135-2024 Annex L, and each profile's page on <https://bacnetstack.com/profiles/>. BIBB definitions: Annex K. Get the stack: <https://store.chipkin.com/services/stacks/bacnet-stack>.
<!-- PROFILE-TABLE:END -->

## References

- **ANSI/ASHRAE Standard 135** (BACnet) - the protocol standard. Object model
  (Clause 12), alarm and event services (Clause 13), services (Clause 15),
  BACnet/IP (Annex J), device profiles (Annex L). Purchase / preview via the
  [ASHRAE store](https://www.ashrae.org/technical-resources/standards-and-guidelines).
- **What is BACnet?** - the BACnet primer:
  <https://bacnetstack.com/documentation/getting-started/bacnet-primer/>.
- **CAS BACnet Stack documentation** - <https://bacnetstack.com/documentation/>.
- **CAS BACnet Stack** - product page:
  <https://store.chipkin.com/services/stacks/bacnet-stack>.
- **CAS BACnet Explorer** - client for testing this device:
  <https://store.chipkin.com/products/tools/cas-bacnet-explorer>.
- **B-EC example** (the Elevator Controller: the same elevator objects, plus
  landing calls and writes) -
  <https://github.com/chipkin/BACnetProfileExample-B-EC-CPP>.
- **B-AAC example** (the alarming/notification-class pattern this reuses) -
  <https://github.com/chipkin/BACnetProfileExample-B-AAC-CPP>.
- **Shared helper used by this example** - [`common/README.md`](common/README.md).

See also [TUTORIAL.md](TUTORIAL.md), [docs/PICS.md](docs/PICS.md),
[CHANGELOG.md](CHANGELOG.md) and [TODO.md](TODO.md) (known gaps).
