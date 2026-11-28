# Robot-Dev

A ready to use **development environment** that I use for my robotics projects.

---

### Requirements
Mandatory:
- Ubuntu 24.04
- Docker Engine

Optional:
- USB serial device (to try udev rules)

---
### Quick Start
```bash
git clone https://github.com/PinaDaniele/robot-dev.git
cd robot-dev
./scripts/setup_machine.sh
docker build -t robot-dev .
docker run -it --rm -v "$PWD":/ws robot-dev
```

---
### Usage
Give a USB device a stable name

Find the device's IDs:

```bash
udevadm info --name=/dev/ttyUSB0 --attribute-walk
```

Put its idVendor and idProduct values into `udev/robot.rules`.
Install the rule, then unplug and replug the device:

```bash
./scripts/install_udev.sh
ls -l /dev/robot_motor
```
Use the device inside the container

```bash
docker run -it --rm --device=/dev/robot_motor -v "$PWD":/ws robot-dev
```

Plug the device in before starting the container.

---
### Project Structure
```text
robot-dev/
├── .github/workflows/ci.yml # ShellCheck and image build on every push and PR
├── .dockerignore # Keeps .git and build output out of the build context
├── Dockerfile # ROS 2 Jazzy development image
├── scripts/
│ ├── install_udev.sh # Installs and reloads the udev rules
│ └── setup_machine.sh # Installs packages and joins the dialout group
└── udev/
└── robot.rules # Stable device names
```
