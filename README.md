![SRD Cockpit Manager for SimHub and iRacing](guides/banner.svg)

# SRD Cockpit Manager

Move closer to the wheel in one car and farther back in another while keeping the field of view you measured for your screens. **Depth** moves the camera through OpenTrack. You can adjust from the cockpit without entering replay and opening the Camera Tool for every car.

iRacing’s driving controls already cover driver height, horizon and FOV. SRD adds three-axis camera movement, saves each car’s view and brings it back automatically after calibration. On triples, preview shared Vanish Y and Orient P values for supported cameras, then decide whether to keep them aligned.

**[Releases](https://github.com/mpagz/srd-cockpit-manager/releases)** · **[User guide](guides/User-Guide.pdf)** · **[Quick start](guides/Quick-Start.pdf)** · **[Report a bug or share feedback](https://github.com/mpagz/srd-cockpit-manager/issues/new/choose)**

![Dashboard with the last saved car and its seat offsets](guides/dashboard.png)

## Try the beta

When a build is available, choose the Windows x64 ZIP under **Releases → Assets**. If no releases are listed, there is no public download yet. The Code button only downloads documentation and feedback forms.

1. Back up your settings and verify the ZIP against the release checksum. Run iRacing once in monitor mode and exit. Close SimHub.
2. Extract the entire ZIP. Open **SRD Setup.exe**, select any extras and review the file list before installing. This beta is unsigned. If Windows blocks it, stop and report the message without private details.
3. Enable the plugin in SimHub and open **SRD Cockpit → Setup guide**. For automatic recall, verify the six directions and complete two parked solo Test Drives.
4. Test a small depth change, exit normally and reopen the same car. Check the saved view in Garage before trying another car.

## Choose your setup

| Hardware or software | What it does | Requirements and limits |
| --- | --- | --- |
| Windows x64, SimHub and iRacing | Hosts SRD and reads saved views | Monitor mode. VR is unverified. |
| Single or triple monitors | Display setup and FOV estimates | Flat or curved. Compare the estimate in iRacing, especially on curved triples. |
| OpenTrack | Moves the viewpoint forward, back, up, down and sideways | Dedicated [2026.1.0 portable copy](https://github.com/opentrack/opentrack/releases) with portable.txt. No webcam needed. |
| Wheel or button box | Maps spare controls to camera adjustments | Use joystick inputs or SimHub Controls and events. Test for duplicate bindings. |
| SimHub Control Mapper | Restores native driving controls automatically while parked | Six distinct virtual buttons. Guided recall is available instead. |
| Stream Deck | Optional keys, status displays and Plus dials | Stream Deck 7.1 or later. Separate Mini, Neo, 15-key, XL and Plus layouts. No automatic imports. |

The table describes intended support. Hardware combinations still need community testing.

## Inside SRD

| Garage | Camera |
| --- | --- |
| ![Sample car views and independent offsets](guides/garage.png) | ![Shared Vanish Y and Orient P preview controls](guides/camera.png) |
| Review saved positions while iRacing is closed. | Preview perspective changes before applying them. |

<details>
<summary>See the installer and calibration controls</summary>

![Installer with optional Stream Deck and OpenTrack controls](guides/setup.png)

![Three verified inputs and the next direction to test](guides/calibration.png)

</details>

## Frequently asked questions

**Does Reset erase my view?** Holding Reset for 1.5 seconds and releasing it zeroes the current car’s three seat offsets. It keeps the base height, horizon and FOV. To undo one click, turn back one click.

**Do I need a Stream Deck?** No. Wheel buttons and button boxes can work alone or alongside a Deck. Use one mapping for each physical button.

**Can I keep my motion software?** Only one program should provide FreeTrack or TrackIR emulation. Check for competing emulation, including ScreenWay, before enabling seat output. SRD setup leaves your motion settings alone.

**What if the Deck says WAIT, SKIPPED or FOCUS SIM?** Open Dashboard → Connection details and history. For WAIT, check the helper. For SKIPPED, exit normally and wait for Ready for iRacing before rejoining. For FOCUS SIM, close menus and click back into the cockpit.

**How do updates work?** Between sessions, open Support and updates → Updates from GitHub. Choose stable releases or include betas. Checking makes a web request to GitHub, which sees your IP. No diagnostic reports or rig settings are uploaded. Installation is manual. Keep the matching kit to remove the runtime or roll back a recognized upgrade.

## Beta limitations and feedback

Use a fresh simulator session to change cars. Switching cars within a session is experimental. Existing custom cameras can be skipped. Unknown plugin builds are protected from replacement. Test in a parked solo session before racing.

[Open an issue](https://github.com/mpagz/srd-cockpit-manager/issues/new/choose) with your version, general hardware, steps and result. Reports are public. Leave out raw logs, exports, personal screenshots, addresses, device IDs, paths and credentials.
