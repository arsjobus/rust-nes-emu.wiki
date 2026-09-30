# Build an Offline Raspberry Pi NES Console

Turn a Raspberry Pi 4 into a small, dedicated NES console that boots directly into a Rust NES emulator and plays locally stored ROMs on a TV.

The finished system is designed to:

- Run a custom compiled Rust NES emulator
- Connect directly to a TV over HDMI
- Support up to two USB controllers
- Store NES ROMs locally
- Run Linux without requiring an Internet connection
- Boot directly into the emulator
- Operate completely offline after setup
- Require no desktop environment during normal operation
- Avoid cloud services, accounts, APIs, or online dependencies

> **Important:** Only use ROMs that you are legally entitled to use.

---

# Build Checklist

## Hardware

- [ ] Raspberry Pi 4 Model B
- [ ] 32GB or larger microSD card
- [ ] 5V / 3A USB-C power supply
- [ ] Micro-HDMI → HDMI cable
- [ ] Raspberry Pi 4 case
- [ ] Raspberry Pi heatsinks/fan
- [ ] USB controller #1
- [ ] USB controller #2
- [ ] TV with HDMI input

## Software

- [ ] Raspberry Pi OS 64-bit
- [ ] Raspberry Pi Imager
- [ ] Rust toolchain
- [ ] Rust NES emulator source code
- [ ] NES ROM files you are legally entitled to use

## Initial Setup

- [ ] Flash Raspberry Pi OS
- [ ] Boot the Raspberry Pi
- [ ] Configure the user account
- [ ] Install required packages
- [ ] Copy/build the emulator
- [ ] Create the ROM directory
- [ ] Test HDMI output
- [ ] Test controller #1
- [ ] Test controller #2
- [ ] Test a ROM
- [ ] Configure emulator startup
- [ ] Configure automatic boot
- [ ] Test reboot
- [ ] Test shutdown
- [ ] Disconnect networking
- [ ] Perform final offline test

## Final Console

- [ ] Pi boots directly into emulator
- [ ] ROM menu works
- [ ] Player 1 controller works
- [ ] Player 2 controller works
- [ ] HDMI output works
- [ ] Audio works
- [ ] Emulator runs without Internet
- [ ] Shutdown works correctly

---

# 1. What We Are Building

The finished system looks like this:

```text
                       ┌──────────────────┐
                       │       TV         │
                       │                  │
                       │    NES GAME      │
                       │                  │
                       └────────▲─────────┘
                                │
                               HDMI
                                │
                     ┌──────────┴──────────┐
                     │   Raspberry Pi 4    │
                     │                     │
                     │       Linux         │
                     │         │           │
                     │   Rust NES Emulator │
                     │         │           │
                     │      /roms/         │
                     │                     │
                     └──────┬───────┬──────┘
                            │       │
                           USB     USB
                            │       │
                       ┌────▼──┐ ┌──▼────┐
                       │ P1    │ │ P2    │
                       │ Gamepad│ │Gamepad│
                       └───────┘ └───────┘
```

The Raspberry Pi is simply acting as a small dedicated computer.

There is no requirement for:

- Internet access
- Wi-Fi
- Ethernet
- Online accounts
- Cloud services
- Game servers
- Web browsers

Once setup is complete, the system can operate completely offline.

---

# 2. Hardware

## Recommended Raspberry Pi

Use a:

**Raspberry Pi 4 Model B**

2GB or 4GB RAM is sufficient for an NES-only emulator.

![Raspberry Pi 4 Model B](https://commons.wikimedia.org/wiki/File:Raspberry_Pi_4_Model_B_-_Top.jpg)

*Image: Raspberry Pi 4 Model B. See the attribution section at the end of this guide.*

The Raspberry Pi 4 has enough processing power for an NES emulator while providing multiple USB ports for controllers.

---

# 3. Parts List

| Part | Recommended |
|---|---|
| Computer | Raspberry Pi 4 Model B |
| RAM | 2GB or 4GB |
| Storage | 32GB+ microSD |
| Power | 5V / 3A USB-C |
| Video | Micro-HDMI → HDMI |
| Controllers | 2 × USB gamepads |
| Cooling | Heatsink + fan |
| Case | Raspberry Pi 4 compatible case |
| Display | HDMI television |

A 32GB microSD card is already considerably more storage than an NES emulator requires.

A larger card can be used if you intend to keep a large collection of legally obtained ROMs.

---

# 4. Raspberry Pi Case

Install the Raspberry Pi into its case.

If your case includes heatsinks, install them according to the manufacturer's instructions.

A fan is optional for an NES emulator, but recommended for a permanent console installation.

The goal is:

```text
┌───────────────────────────┐
│        Raspberry Pi       │
│                           │
│       ┌─────────┐         │
│       │ heatsink│         │
│       └─────────┘         │
│                           │
│ USB USB USB USB           │
│                           │
│ HDMI              USB-C   │
└───────────────────────────┘
```

Do not enclose the Pi in a case that blocks its ventilation.

---

# 5. Prepare the microSD Card

Raspberry Pi OS is the official operating system for Raspberry Pi computers.

Raspberry Pi recommends using Raspberry Pi Imager to install Raspberry Pi OS.

Download Raspberry Pi Imager:

https://www.raspberrypi.com/software/

Install it on your Mac, Windows PC, or Linux computer.

---

# 6. Flash Raspberry Pi OS

Insert the microSD card into your computer.

Open Raspberry Pi Imager.

Select:

```text
Raspberry Pi Device
        ↓
Raspberry Pi 4
```

Then select:

```text
Raspberry Pi OS
64-bit
```

Select your microSD card as the storage device.

---

# 7. Configure the Initial Installation

Before writing the card, configure the initial system.

Create your Linux username and password.

You can also configure Wi-Fi for the initial installation if desired.

> Wi-Fi is only being used here as a temporary setup convenience. The final console does not require Internet access.

Write the image to the microSD card.

Wait for the operation to complete.

Safely eject the card.

---

# 8. First Boot

Insert the microSD card into the Raspberry Pi.

Connect:

```text
Pi
 │
 ├── HDMI → TV
 │
 ├── USB → Controller 1
 │
 ├── USB → Controller 2
 │
 └── USB-C → Power
```

Turn on the TV and select the appropriate HDMI input.

Power on the Raspberry Pi.

The first boot may take longer than subsequent boots.

---

# 9. Update the Initial System

During initial setup, connect the Raspberry Pi to your network.

Open a terminal.

Run:

```bash
sudo apt update
```

Then:

```bash
sudo apt upgrade
```

Reboot:

```bash
sudo reboot
```

At this point the Raspberry Pi should be fully updated.

---

# 10. Install Development Dependencies

The exact dependencies depend on the Rust NES emulator.

For an SDL2-based emulator, install the development packages required by the project.

For example:

```bash
sudo apt install build-essential pkg-config libsdl2-dev git
```

If your emulator uses additional libraries, install those as required by the project.

---

# 11. Install Rust

Install Rust using rustup:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Restart your shell or load the Rust environment:

```bash
source "$HOME/.cargo/env"
```

Verify:

```bash
rustc --version
```

and:

```bash
cargo --version
```

---

# 12. Copy the Emulator Source

Clone your NES emulator repository or copy the project onto the Raspberry Pi.

For example:

```bash
git clone YOUR_REPOSITORY_URL
```

Then:

```bash
cd YOUR_PROJECT
```

Alternatively, copy the project from another computer using `scp`.

---

# 13. Build the Emulator

Build the release version:

```bash
cargo build --release
```

The executable should appear under:

```text
target/release/
```

For example:

```text
target/release/nes-emulator
```

Test it:

```bash
./target/release/nes-emulator
```

Do not proceed to automatic startup until the emulator works correctly when launched manually.

---

# 14. Create the Console Directory

Create a dedicated directory for the final console:

```bash
sudo mkdir -p /opt/nes
```

Create the ROM directory:

```bash
sudo mkdir -p /opt/nes/roms
```

Your final installation will look approximately like:

```text
/opt/nes/
├── emulator
├── roms/
│   ├── game1.nes
│   ├── game2.nes
│   └── pong.nes
└── config/
```

---

# 15. Install the Emulator

Copy the release executable:

```bash
sudo cp target/release/nes-emulator /opt/nes/emulator
```

Make sure it is executable:

```bash
sudo chmod +x /opt/nes/emulator
```

Test:

```bash
/opt/nes/emulator
```

---

# 16. Install Your ROMs

Copy your legally obtained ROM files into:

```text
/opt/nes/roms/
```

For example:

```bash
sudo cp *.nes /opt/nes/roms/
```

The directory might eventually look like:

```text
/opt/nes/roms/

pong.nes
game1.nes
game2.nes
game3.nes
```

Your emulator should treat this directory as its local game library.

---

# 17. Recommended ROM Menu

For a console-style experience, the emulator should be able to start without a ROM argument:

```bash
/opt/nes/emulator
```

The emulator should scan:

```text
/opt/nes/roms/
```

and display something like:

```text
============================

          NES

============================

> Pong
  Game 1
  Game 2
  Game 3

============================

A      Select
B      Back
START  Play
```

This allows the Raspberry Pi to function as a standalone console.

---

# 18. Connect the Controllers

Plug the first USB controller into the Raspberry Pi.

Plug the second USB controller into another USB port.

The Raspberry Pi 4 has four USB ports, so a USB hub is not required for two controllers.

Your emulator should detect both controllers.

A useful development diagnostic is:

```text
Controller 0: USB Gamepad
Controller 1: USB Gamepad
```

Map them as:

```text
Controller 0 → NES Player 1
Controller 1 → NES Player 2
```

Recommended NES mapping:

```text
USB              NES

D-Pad            D-Pad
A                A
B                B
Start            START
Select           SELECT
```

---

# 19. Test Player 1

Launch the emulator.

Verify:

- [ ] D-pad works
- [ ] A works
- [ ] B works
- [ ] Start works
- [ ] Select works

Test an actual game.

---

# 20. Test Player 2

Connect the second controller.

Verify:

- [ ] Controller 2 is detected
- [ ] Player 2 input works
- [ ] Player 1 still works
- [ ] Both controllers can be used simultaneously

For a two-player game, verify both players can control the game at the same time.

---

# 21. Make the Emulator Start Automatically

Once the emulator works manually, configure Linux to launch it automatically.

Create a systemd service:

```bash
sudo nano /etc/systemd/system/nes-console.service
```

Add:

```ini
[Unit]
Description=NES Console
After=graphical.target

[Service]
Type=simple
User=nes
WorkingDirectory=/opt/nes
ExecStart=/opt/nes/emulator
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
```

Save the file.

---

# 22. Create the Console User

If you haven't already created a dedicated user:

```bash
sudo adduser nes
```

Give the user ownership of the emulator directory:

```bash
sudo chown -R nes:nes /opt/nes
```

If your emulator requires access to input devices, make sure the user has the necessary Linux permissions/groups.

---

# 23. Enable the Emulator Service

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service:

```bash
sudo systemctl enable nes-console
```

Start it:

```bash
sudo systemctl start nes-console
```

Check its status:

```bash
sudo systemctl status nes-console
```

If everything is working, the emulator should now be running automatically.

---

# 24. Reboot Test

Run:

```bash
sudo reboot
```

Watch the TV.

The desired startup sequence is:

```text
Raspberry Pi power
        ↓
Linux boot
        ↓
NES emulator
        ↓
ROM menu
```

The user should not have to open a terminal.

---

# 25. Make Shutdown Safe

Do not simply remove power while Linux is running.

The emulator should provide a shutdown option.

For example:

```text
============================

          MENU

============================

> Resume
  Reset
  Options
  Shutdown

============================
```

Selecting `Shutdown` should ultimately execute:

```bash
systemctl poweroff
```

This allows the Raspberry Pi to shut down cleanly.

---

# 26. Optional Physical Power Button

A physical shutdown button can be added later using one of the Raspberry Pi GPIO pins.

The desired behavior is:

```text
PRESS BUTTON
     ↓
shutdown requested
     ↓
Linux shuts down
     ↓
screen goes blank
     ↓
power can safely be removed
```

This is optional but makes the system feel much more like a dedicated console.

---

# 27. Remove Internet Dependence

Once the system is completely configured and tested:

1. Disconnect Ethernet.
2. Disconnect Wi-Fi.
3. Reboot.
4. Test the emulator.
5. Test the controllers.
6. Start several ROMs.
7. Shut the system down.

The emulator should continue functioning normally.

The final system should not depend on:

- Internet access
- DNS
- HTTP requests
- APIs
- online authentication
- cloud services

Everything required to play should be stored locally.

---

# 28. Optional: Disable Networking Completely

If you want the Pi to be explicitly configured as an offline appliance, networking can be disabled.

The simplest approach is simply:

```text
Do not connect Ethernet.
Do not configure Wi-Fi.
```

For a stronger offline configuration, disable the networking services/interfaces after you have completed all updates and installation.

---

# 29. Final Directory Layout

The finished installation can look like:

```text
/opt/nes/
│
├── emulator
│
├── roms/
│   ├── game1.nes
│   ├── game2.nes
│   ├── game3.nes
│   └── pong.nes
│
└── config/
    └── emulator.toml
```

And:

```text
/etc/systemd/system/
└── nes-console.service
```

---

# 30. Final Startup Flow

The finished console should behave like this:

```text
                 POWER ON
                    │
                    ▼
             Raspberry Pi 4
                    │
                    ▼
                  Linux
                    │
                    ▼
             systemd service
                    │
                    ▼
             Rust NES Emulator
                    │
                    ▼
               ROM MENU
                    │
             ┌──────┴──────┐
             │             │
             ▼             ▼
         Controller 1  Controller 2
             │             │
             └──────┬──────┘
                    ▼
                 NES GAME
                    │
                    ▼
                    TV
```

---

# 31. Final Test Checklist

## Boot

- [ ] Power on
- [ ] Raspberry Pi boots
- [ ] Emulator launches automatically
- [ ] No terminal required
- [ ] No desktop required

## Video

- [ ] HDMI works
- [ ] Correct resolution
- [ ] Game fills the desired portion of the screen
- [ ] No graphical corruption

## Audio

- [ ] Game audio works
- [ ] TV receives audio over HDMI

## Controller 1

- [ ] D-pad
- [ ] A
- [ ] B
- [ ] Start
- [ ] Select

## Controller 2

- [ ] D-pad
- [ ] A
- [ ] B
- [ ] Start
- [ ] Select

## ROMs

- [ ] ROM menu works
- [ ] ROMs load
- [ ] Games run correctly
- [ ] Multiple ROMs can be launched

## Offline

- [ ] Ethernet disconnected
- [ ] Wi-Fi disconnected
- [ ] Emulator still starts
- [ ] ROM menu still works
- [ ] Games still work

## Shutdown

- [ ] Emulator shutdown option works
- [ ] Linux shuts down cleanly
- [ ] No forced power removal required

---

# 32. Troubleshooting

## Emulator doesn't start

Check the service:

```bash
sudo systemctl status nes-console
```

View recent logs:

```bash
journalctl -u nes-console -b
```

Try running the emulator manually:

```bash
/opt/nes/emulator
```

---

## Controller isn't detected

Check Linux input devices:

```bash
ls /dev/input/
```

Then check that the controller is visible to the input system.

---

## Player 2 doesn't work

Make sure the emulator distinguishes between:

```text
Controller 0
Controller 1
```

rather than assigning every controller to Player 1.

---

## HDMI doesn't display

Check:

- HDMI cable
- correct TV HDMI input
- micro-HDMI connector
- Raspberry Pi power supply
- TV resolution compatibility

Test the Pi with the emulator stopped first to determine whether the problem is Linux/HDMI or the emulator itself.

---

## Emulator works manually but not during boot

Check:

```bash
sudo systemctl status nes-console
```

Then:

```bash
journalctl -u nes-console -b
```

Common causes include:

- incorrect executable path
- wrong user
- missing permissions
- missing environment variables
- graphics subsystem not ready
- controller devices unavailable at startup

---

# 33. Recommended Project Structure

For a GitHub project, keep the hardware guide separate from the emulator source:

```text
your-project/
│
├── src/
├── Cargo.toml
├── roms/
├── docs/
│   ├── raspberry-pi-console.md
│   └── images/
│       └── raspberry-pi-4-top.jpg
├── README.md
└── LICENSE
```

Then link to the guide from your README:

```markdown
## Raspberry Pi Console

Want to turn the emulator into a dedicated offline NES console?

See the complete guide:

[Build an Offline Raspberry Pi NES Console](docs/raspberry-pi-console.md)
```

---

# 34. Image Attribution

The guide uses a Raspberry Pi image from Wikimedia Commons.

### Raspberry Pi 4 Model B

Source:

https://commons.wikimedia.org/wiki/File:Raspberry_Pi_4_Model_B_-_Top.jpg

License:

**CC BY-SA 4.0**

Check the original Wikimedia Commons page for the current author and complete attribution information before redistributing the image.

If you replace the image with another Commons image, update this section to match that image's exact license and author information.

---

# 35. License Note

This guide is separate from the licenses of:

- Raspberry Pi hardware
- Raspberry Pi OS
- Rust
- SDL2
- controller hardware
- third-party photographs
- ROM files

Check the applicable license for each third-party component.

In particular, **do not include commercial NES ROMs in this repository unless you have the appropriate rights to redistribute them.**

---

# 36. Finished!

You now have a dedicated offline NES console:

```text
             ┌──────────────────────┐
             │       HDMI TV        │
             └──────────▲───────────┘
                        │
                   Raspberry Pi
                        │
              ┌─────────┴─────────┐
              │                   │
          Controller 1        Controller 2
              │                   │
              └─────────┬─────────┘
                        │
                 Rust NES Emulator
                        │
                    Local ROMs
                        │
                    Linux OS
                        │
                  NO INTERNET
```

Turn it on.

Select a game.

Play.

The system does not need an Internet connection to operate.
