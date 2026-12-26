# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Updated to CAS BACnet Stack 6.x `1cafa459` (6.4.0, 2026-12-25); no example code
  changed. The PICS Firmware Revision is now 6.4.0.0.
- **VeriBACnet project** refreshed on stack 6.4.0: 173 tests selected, was 171. The run on 2026-12-25 (VeriBACnet 0.22.0, unattended): 75 PASS, 98 SKIP, 0 FAIL.
  `tests/veribacnet/RESULTS.md` still describes an earlier run.

## [1.4.0] - 2026-12-09

### Added

- **`--dcc-password <string>`**: the DeviceCommunicationControl password is set
  at start-up (default empty: no password required) instead of a constant in
  `main.cpp`; `--help` lists it, and a `FYI:` line says when one is set (never
  what it is). The check is `CASExampleHelper::PasswordMatches`.
- **`tests/dcc_test.py`**: a wrong or missing password refused with
  PASSWORD_FAILURE, the deprecated DISABLE with SERVICE_REQUEST_DENIED,
  DISABLE_INITIATION and ENABLE accepted with the right one; without
  `--dcc-password` no password is needed.

### Changed

- `common/` updated to 3.7.0 (shared password check, `--help` hook).
- The simulation's console lines start with `Simulation:` (was `SIMULATION:`),
  as in the rest of the series.
- `configuration_test.py` checks that `--help` lists `--dcc-password`;
  `discovery_test.py` describes the three Network Port checks instead of citing
  tracker numbers.
- Updated to CAS BACnet Stack 6.x `343774c8` (6.3.0, 2026-12-09). The PICS
  Firmware Revision is now 6.3.0.0, and the VeriBACnet project (device snapshot,
  EPICS and IUT description) is re-captured from the 6.3.0 build.
- **README in the series order:** "What is the B-EM profile?" (the profile
  quote moved out of the Status box), the device, the scenario (with what is
  simulated, COV on several properties, the elevator objects and the alarms
  under it), what the example supports, and the rest. The internal feature
  codes are no longer headings: "F-COVM" is "COV on several properties
  (DS-COVM-B)" and "F-ELEVATOR" is "The elevator objects" (#9). One sentence
  says why the `Recipient_List` write is not the DS-WP-B BIBB, though
  `Protocol_Services_Supported` lists WriteProperty (#9).
- **`BACnetStack_AddElevatorGroupObject` and the Positive Integer Value** (#9):
  the README now says plainly that the call fails unless Positive Integer Value
  1 exists first, although the stack's doc comment says the call creates it;
  re-checked at 6.1.2.
- **Links to the stack documentation on bacnetstack.com:** the B-EM and B-EC
  profile pages, every BIBB in the table, building the examples and presets
  (with what `STACK_OPTION_PROFILE_B_EM` leaves out), troubleshooting and debug
  logging, the new-device checklist, object types, serving property values, the
  property callbacks, the Network Port, the `BACnetStack_Tick()` lifecycle,
  DeviceCommunicationControl, COV and alarms, and DS-COVM-B (#9). The README's
  "What is BACnet?" now points to the BACnet primer.
- **The profile example table** links each profile to its bacnetstack.com page,
  and names the stack issues blocked examples wait on without linking them.
- **`main.cpp`:** the file header says what the example does instead of which
  repositories copy it, and no longer points to a README section that does not
  exist (#9). Sections are numbered 1 to 6 by what they do (the old 1, 2,
  2b-2d and 3) and named after it, not after feature codes. The property
  callback section and the DeviceCommunicationControl section explain the
  `errorCode` argument themselves instead of pointing to other repositories.
  The unused Network Port `APDU_Length` branch is removed (the stack answers
  it). The DeviceCommunicationControl password check is one function,
  `PasswordAccepted`, as in B-EC.
- **Plain words, no internal material:** feature tags, "canonical" copy notes,
  history notes, private stack issue links, references to files the reader
  does not have (`docs/colour-table.md`), and undefined terms ("Peer",
  "Failure Mode", "Profile Function", "Simulation") are gone from the code,
  README, TUTORIAL, PICS, `docs/objects.json`, TODO and the Wire Tests. A
  declined `Object_Name` is described as reading "Object <type>,<instance>",
  as the stack now answers. Where the code came from is in AGENTS.md.
  `docs/plan.md` (a stub) is removed.
- **TODO.md lists only open items.** Moved here from it: after a car door fault
  cleared, a held `Passenger_Alarm` was not re-judged (stack #3967), and
  `SetPropertySubscribable` left `COV_Increment` absent (stack #4602); both were
  fixed in the stack at `1e7dffe2b`.
- `common/` 3.7.0 also keeps the device clock it hands the stack
  (`SetClockOffsetSeconds`, `GetDeviceTime`), for the examples that execute
  TimeSynchronization; this example does not, so nothing changes here.
- Each service is enabled with its own `BACnetStack_SetServiceEnabled` call and
  error message, as in the series template (B-SS-CPP), instead of a table and a
  loop.
- CI: the checkout no longer leaves the access token in `.git/config`
  (`persist-credentials: false`). The Wire Tests step is named "Wire Tests": it
  runs every script in `tests/`, not only discovery.
- docs/PICS.md gives Firmware Revision 6.1.2.0, the stack this example is built
  on.

### Fixed

- **TUTORIAL and AGENTS said no WriteProperty is enabled.** WriteProperty is
  enabled for Notification Class 1's `Recipient_List`, and every other write is
  refused with write-access-denied (not rejected as an unsupported service).
- **Stale text about the passenger alarm:** the README's Run section and a
  `main.cpp` comment said the alarm is simulated on a 30-second timer; it is
  pressed with the `s` key (or the test-only control channel).
- **The VeriBACnet project matches this build again**, so its 7.1.1 and 7.1.3
  pass (they failed). The device snapshot is re-captured; the EPICS and IUT
  description give Firmware_Revision 6.1.2.0 (they had 6.0.23.0), and the EPICS
  lists the Network Port's BBMD_Accept_FD_Registrations,
  BBMD_Broadcast_Distribution_Table and BBMD_Foreign_Device_Table, which stack
  6.1.2 lists on every BACnet/IP port it can make a BBMD (Table 12-71.3,
  footnote 4).

## [1.3.1] - 2026-11-02

Built on CAS BACnet Stack 6.x (`1e7dffe2b`).

### Changed

- **CAS BACnet Stack moved to 6.x `1e7dffe2b`.**
- **Vendored `common/` updated to 3.6.1**; see `common/CHANGELOG.md`. At this
  stack revision the example chooses the address of a broadcast the stack sends
  without a destination address, such as the I-Am that answers a Who-Is. Such a
  broadcast now also goes, as a unicast, to the last peer that sent from a UDP
  port other than the example's own, so a client on the same computer but on
  another port hears the answer. Only frames the stack addresses itself are
  copied (network layer messages, I-Am and I-Have); event notifications are not.
- **README**: the profile example table is the same in every example (each
  blocked example names its open stack issue).

## [1.3.0] - 2026-10-27

Built on CAS BACnet Stack 6.x (`69b6249f`).

### Added

- **`--deviceName <text>`** sets the Device's Object_Name at start-up, like
  `--deviceID` sets its instance (ASHRAE 135-2024 cl. 12.1.1.3 and 12.1.1.4).
  Object_Name must be unique on the internetwork, so two units can now be
  installed together. The default is unchanged (`Chipkin Example B-EM`); a name
  must be 1 to 255 bytes with no control characters, otherwise a warning is
  printed and the default is kept.
- **`--xml`** prints each received and sent frame as an XML block.

### Changed

- **Notification Class 1's Recipient_List is writable**, so a commissioning
  tool can choose who hears the alarms. The default entry is the standard
  local-broadcast entry of cl. 12.21 (Process Identifier 0), and a written list
  lasts until the example restarts. This is the only property that accepts
  WriteProperty; every other write is refused with write-access-denied, and
  WritePropertyMultiple is still not supported.
- **`--help` lists only the options the example reads.** It no longer lists
  `--dcc-password`; the DeviceCommunicationControl password is the
  `DCC_PASSWORD` constant in `main.cpp`.
- **Test scripts** under `tests/` default to this example's own port, 47832.
- Vendored `common/` updated to 3.5.0; see `common/CHANGELOG.md`.
- **Documentation**: the PICS lists the COV notifications the device initiates,
  documents Database_Revision as 10, and now matches what the device serves
  (Lift required properties, `Property_List` on the Elevator Group, Lift,
  Escalator and Positive Integer Value). No behaviour change.

### Fixed

- **Analog Input 1 now has COV_Increment** (read-only, 1.0), as required by
  cl. 12.2 for an Analog Input that supports COV reporting.
- **Requests no longer go unanswered on Windows**: a request arriving just as
  a receive timed out could be silently discarded (vendored `common/` 3.4.1).

## [1.2.0] - 2026-10-16

Built on CAS BACnet Stack 6.x (`64b2cfac5`, 6.0.23).

The example now monitors a moving lift car and reports its faults (ANSI/ASHRAE
135-2024 Annex L.13.3). This release also rolls up the earlier 1.0.1 through
1.1.0 work, which was never released separately.

### Added

- **Lift car simulation** (`simulation/ElevatorCar.cpp`, see README "What is
  Simulation"): floors 1 to 8, one floor every 2 seconds, a door cycle,
  collective control, and a doorway that can be obstructed. After three failed
  closes the car raises `DOOR_CLOSING_FAULT` and serves no stops until the door
  closes. Simulated passengers ride a fixed tour when the car is idle.
- **Lift 1 presents the car**: `Car_Position`, `Car_Moving_Direction`,
  `Car_Door_Status`, `Fault_Signals`, `Registered_Car_Call` and
  `Landing_Door_Status` are live. `Car_Position`, `Car_Moving_Direction` and
  `Car_Door_Status` are subscribable (DS-COVM-B).
- **Lift fault reporting** (FAULT_LISTED, cl. 12.59): a car fault sets
  `Reliability` to `FAULTS_LISTED` and `Event_State` to `FAULT`, and
  Notification Class 1's recipients receive a to-fault notification.
- **`Number_Of_APDU_Retries`** is 3 (cl. 12.11.29).
- **`s` key** presses and releases the car's passenger alarm button.
- **Automated self-tests** under `tests/`: car monitoring over COV and
  ReadPropertyMultiple, car fault handling, and passenger alarm and
  acknowledgement.

### Changed

- **Segmentation is supported** (`segmented-both`, 16 segments, 5000 ms segment
  timeout); `docs/PICS.md` updated.
- **Protocol_Revision** is 30.
- **The passenger alarm** is driven by the car's alarm button, not a 30-second
  timer.
- **`Assigned_Landing_Calls`** is always empty, since a monitor's group takes
  no landing calls.
- **Device renamed** from "Rainbow" to "Chipkin Example B-EM" so examples from
  this series can be told apart on one network.
- **Build** uses the stack's source mode by default
  (`cmake -B build -S .` then `cmake --build build --config Release`); no
  prebuilt static library step is needed.
- **Documentation** restructured into README, `TUTORIAL.md` and `docs/PICS.md`;
  the README now says plainly what the example does and does not model.
- Vendored `common/` updated to 3.4.0 (a broadcast addressed to the socket's
  own address now goes to the subnet broadcast).
- Application_Software_Version is 1.2.0.

### Fixed

- **Elevator Group 1 `Landing_Calls`** could not be read (read-access-denied);
  it now reads as an empty list. `Landing_Call_Control` is no longer present,
  because the standard requires it to be writable (cl. 12.58.10) and this
  device is read-only.
- **`Application_Software_Version` and `Firmware_Revision`** were hard-coded
  and stale; they now follow the example and stack versions.

## [1.0.0] - 2026-09-15

Built on CAS BACnet Stack 6.x (`abd4cee1`, 6.0.21).

### Added

- **Initial B-EM (Elevator Monitor) example** with the full required BIBB set:
  DS-RP-B, DS-RPM-B, DS-COV-B, DS-COVM-B, AE-N-I-B, AE-ACK-B, AE-INFO-B,
  DM-DDB-B, DM-DOB-B and DM-DCC-B.
- **Objects**: Analog Input 1, Binary Input 1, Multi-State Input 1, Network
  Port 1, Elevator Group 1, Lift 1, Escalator 1, Notification Class 1, and a
  Positive Integer Value for the Elevator Group's Machine_Room_ID.
- **Multi-property COV**: Analog Input 1's `Present_Value` and `Status_Flags`
  can be subscribed with one SubscribeCOVPropertyMultiple request.
- **Intrinsic alarm** on Lift 1's `Passenger_Alarm`, routed through
  Notification Class 1. The device accepts no writes.
- Generated "Objects and properties" tables in the README.
