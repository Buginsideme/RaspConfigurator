# RaspConfigurator

![GitHub stars](https://img.shields.io/github/stars/Buginsideme/RaspConfigurator?style=flat-square)
![GitHub forks](https://img.shields.io/github/forks/Buginsideme/RaspConfigurator?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi-red?style=flat-square&logo=raspberry-pi)
![Shell](https://img.shields.io/badge/shell-Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)

A shell script to quickly set up a fresh Raspberry Pi environment. It automatically installs your favorite editors, programs, and Python libraries — fully customizable to fit your needs.

---

## ✨ Features
- Installs editors, programs and Python libraries in one shot
- Fully customizable via simple text files
- Supports one-line remote execution
- Sets up NoMachine for remote desktop access
- Configures USB Gadget mode

---

## ⚙️ Requirements
- Raspberry Pi with a fresh OS install
- Internet connection
- `curl` and `git` installed

---

## 🚀 Usage

### Quick start (default setup)
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/Buginsideme/RaspConfigurator/refs/heads/main/main)"
```

### Manual setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Buginsideme/RaspConfigurator.git
   cd $HOME/RaspConfigurator
   ```
2. Add the programs you want to install to [packages.txt](file/packages.txt)
3. Add the Python libraries you need to [requirements.txt](file/requirements.txt)
4. Run the script:
   ```bash
   chmod +x main
   ./main
   ```

---

## 📋 After Installation

> [!IMPORTANT]
> Check the [NoMachine](https://download.nomachine.com/it/download/?id=29&platform=linux&distro=raspberry) version in the [bootstrap](lib/bootsrap) file before running.

- Switch to **x11** before running the script to avoid a black screen in NoMachine:
  ```bash
  sudo raspi-config
  ```
  See: [NoMachine black screen fix](https://kb.nomachine.com/TR10U11031)

- Enable USB Gadget mode:
  ```bash
  sudo rpi-usb-gadget on
  sudo reboot now
  ```
  See: [rpi-usb-gadget guide](https://github.com/raspberrypi/rpi-usb-gadget)

---

## 🔗 References
- [Oh-my-bash](https://github.com/ohmybash/oh-my-bash)
- [NeoVim](https://neovim.io/doc/install/)
- [LazyVim](https://www.lazyvim.org/)
- [NoMachine for Raspberry Pi](https://www.nomachine.com/support/documents/getting-started-with-nomachine-for-raspberry-pi)

---

## 📌 To-Do

### ⏳ In Progress
- [ ] Test it on the Pi Zero
- [ ] Command to run it directly
- [ ] Add badges

### ✅ Completed
- [x] Add NoMachine
- [x] Add usage section
- [x] Add description
- [x] Code refactoring
- [x] Improve description
- [x] Add Python and virtual env support
