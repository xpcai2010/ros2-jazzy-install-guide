# ROS 2 Jazzy Jalisco Installation Guide

A step-by-step guide to installing ROS 2 Jazzy Jalisco on Ubuntu 24.04 LTS (Noble Numbat).

## Requirements

### Hardware
- x86_64 (amd64) architecture processor
- Minimum 4 GB RAM (8 GB+ recommended)
- At least 10 GB of free disk space

### Software
- **Ubuntu 24.04 LTS (Noble Numbat)** — Jazzy officially targets this release
- UTF-8 locale configured

### Upgrading from Ubuntu 22.04

If you are on Ubuntu 22.04, you must upgrade to 24.04 first:

```bash
# Update all packages (including held-back ones)
sudo apt update && sudo apt upgrade -y
sudo apt full-upgrade -y

# Install the upgrade tool and configure for LTS upgrades
sudo apt install update-manager-core -y
sudo sed -i 's/Prompt=never/Prompt=lts/' /etc/update-manager/release-upgrades

# Start the upgrade (interactive, follow the prompts)
sudo do-release-upgrade

# Reboot when prompted
```

> **Note:** Resolve all held-back packages with `sudo apt full-upgrade -y` before running `do-release-upgrade`, otherwise the upgrade tool will refuse to proceed.

## Installation Steps

### 1. Set Locale

Ensure your system locale is set to UTF-8:

```bash
locale  # Verify UTF-8

# If not set, configure it:
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

### 2. Add the ROS 2 Repository

```bash
# Install prerequisites
sudo apt update && sudo apt install curl software-properties-common -y

# Add the universe repository
sudo add-apt-repository universe

# Add the ROS 2 GPG key
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

# Add the ROS 2 apt repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu noble main" \
  | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### 3. Install ROS 2 Jazzy

Choose one of the following install options:

```bash
sudo apt update
```

**Desktop install (recommended)** — includes RViz, demos, and tutorials:
```bash
sudo apt install ros-jazzy-desktop -y
```

**Base install** — communication libraries, message packages, command line tools (no GUI):
```bash
sudo apt install ros-jazzy-ros-base -y
```

### 4. Source the Setup Script

Add ROS 2 to your shell environment:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source /opt/ros/jazzy/setup.bash
```

### 5. Verify Installation

```bash
# Check ROS 2 is accessible
ros2 doctor --report

# Run the demo talker/listener
# Terminal 1:
ros2 run demo_nodes_cpp talker

# Terminal 2:
ros2 run demo_nodes_cpp listener
```

## Optional: Install Development Tools

```bash
# colcon build tool
sudo apt install python3-colcon-common-extensions -y

# rosdep for managing dependencies
sudo apt install python3-rosdep2 -y
rosdep update
```

## Troubleshooting

| Issue | Solution |
|---|---|
| `do-release-upgrade` says "install all available updates" | Run `sudo apt full-upgrade -y` to install held-back packages, then reboot |
| `do-release-upgrade` says "reboot required" | Run `sudo reboot`, then retry |
| `ros2: command not found` | Run `source /opt/ros/jazzy/setup.bash` or open a new terminal |
| GPG key errors during `apt update` | Re-download the key (Step 2) |
| `rqt_graph` blank / GUI tools not rendering | See [Conda + ROS 2 Conflict](#conda--ros-2-conflict) and [Wayland Display Issues](#wayland-display-issues) below |

### Conda + ROS 2 Conflict

If you have Conda (Anaconda/Miniconda) installed, it will override the system Python that ROS 2 depends on. This causes ROS 2 GUI tools like `rqt_graph` to fail silently — the window opens but nothing renders.

**Root cause:** ROS 2 apt packages (including `python3-pydot`, which `rqt_graph` needs) install into the system Python's site-packages at `/usr/lib/python3/dist-packages`. When Conda is active, ROS 2 tools use Conda's Python instead, which doesn't have those packages.

**Solution:** Deactivate Conda before using ROS 2:

```bash
conda deactivate
source /opt/ros/jazzy/setup.bash
```

**Recommended:** Add a helper function to your `~/.bashrc` so you can switch easily:

```bash
ros2_env() {
    conda deactivate 2>/dev/null
    source /opt/ros/jazzy/setup.bash
    export QT_QPA_PLATFORM=xcb
    echo "ROS 2 Jazzy environment ready"
}
```

Then type `ros2_env` in any terminal to activate the ROS 2 environment cleanly.

### Wayland Display Issues

Ubuntu 24.04 uses Wayland by default. ROS 2 Qt-based tools (rqt_graph, RViz) may show EGL/Mesa errors:

```
libEGL warning: failed to get driver name for fd -1
MESA: error: ZINK: failed to choose pdev
```

**Solution:** Force Qt to use X11 instead of Wayland:

```bash
export QT_QPA_PLATFORM=xcb
```

This is already included in the `ros2_env` helper function above.

## References

- [ROS 2 Jazzy Official Documentation](https://docs.ros.org/en/jazzy/)
- [ROS 2 Installation Guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
- [Ubuntu Release Upgrade Guide](https://ubuntu.com/server/docs/how-to-upgrade-your-release)
