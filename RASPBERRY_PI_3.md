# Raspberry Pi 3 Setup Guide

This guide provides specific instructions for setting up and running pypboy on a Raspberry Pi 3 Model B/B+.

> **💡 Tip:** Want to develop and test on your PC first? See [DEVELOPMENT.md](DEVELOPMENT.md) for setting up a parallel PC development environment for faster iteration!

## Hardware Requirements

- Raspberry Pi 3 Model B or B+
- MicroSD card (16GB+ recommended)
- Display (720x720 recommended, but other resolutions work)
- Power supply (5V 2.5A minimum)
- Keyboard for initial setup and navigation
- Optional: GPIO buttons for physical controls

## Software Requirements

- Raspberry Pi OS (32-bit recommended for Pi 3)
- Python 3.7 or higher

## Installation

### 1. Update Your System

Start with a fresh Raspberry Pi OS installation and update it:

```bash
sudo apt update
sudo apt upgrade -y
```

### 2. Install System Dependencies

Install required system packages for pygame and graphics libraries:

```bash
sudo apt install -y python3-pip python3-venv git
sudo apt install -y libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev
sudo apt install -y libfreetype6-dev libportmidi-dev libjpeg-dev
sudo apt install -y python3-dev python3-numpy
```

### 3. Clone the Repository

```bash
cd ~
git clone https://github.com/zapwizard/pypboy.git
cd pypboy
```

### 4. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5. Install Python Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**Note:** On Raspberry Pi 3, installing NumPy and other packages may take 10-20 minutes due to the ARM processor. Be patient!

If you encounter issues with NumPy, you can install the system package first:

```bash
sudo apt install -y python3-numpy
pip install -r requirements.txt --no-build-isolation
```

### 6. Configure Display Settings (Optional)

Edit `settings.py` to match your display resolution. For the recommended 720x720 display:

```python
WIDTH = 720
HEIGHT = 720
FULLSCREEN = True  # Set to True for fullscreen mode
```

For standard displays, you might want:

```python
WIDTH = 800
HEIGHT = 600
FULLSCREEN = False
```

### 7. Run the Application

```bash
python main.py
```

If running remotely via SSH:

```bash
export DISPLAY=:0
python main.py
```

## Performance Optimization for Raspberry Pi 3

The Raspberry Pi 3 has limited processing power compared to newer models. Here are some tips:

### 1. Reduce Frame Rate

In `settings.py`, lower the frame rate if you experience lag:

```python
frame_per_second = 24  # Default is 32, try 24 or even 16
```

### 2. Disable Waveform Visualization

If the radio module is slow, you can reduce waveform complexity:

```python
waveform_rate = 32  # Default is 48
waveform_fps = 8    # Lower values = better performance
```

### 3. Use Cached Maps

To improve map loading performance:

1. First run: Set `LOAD_CACHED_MAP = False` in `settings.py`
2. Run the application once to generate the cache
3. Set `LOAD_CACHED_MAP = True` for faster loading on subsequent runs

### 4. Overclock Your Pi 3 (Optional)

For better performance, you can overclock your Pi 3. Edit `/boot/config.txt`:

```bash
sudo nano /boot/config.txt
```

Add these lines (use at your own risk):

```
# Overclock settings for Pi 3
over_voltage=2
arm_freq=1350
gpu_freq=500
```

Reboot after making changes:

```bash
sudo reboot
```

**Warning:** Overclocking can reduce the lifespan of your Pi and may cause instability. Ensure adequate cooling!

## GPIO Setup (Optional)

If you're building a physical Pip-Boy with buttons:

### Pin Configuration

The GPIO pins are configured in `settings.py`. Example configuration:

```python
GPIO_ACTIONS = {
    4: "module_stats",      # GPIO 4  (Pin 7)
    17: "module_items",     # GPIO 17 (Pin 11)
    27: "module_map",       # GPIO 27 (Pin 13)
    22: "dial_down",        # GPIO 22 (Pin 15)
    25: "dial_up",          # GPIO 25 (Pin 22)
}
```

### Testing GPIO

Use the included `gpio.py` script to test your button connections:

```bash
python gpio.py
```

Press your buttons to verify they're working correctly.

## Auto-Start on Boot

To launch pypboy automatically when your Pi starts:

### Method 1: Using systemd

Create a service file:

```bash
sudo nano /etc/systemd/system/pypboy.service
```

Add the following content:

```ini
[Unit]
Description=Pypboy Interface
After=graphical.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/pypboy
Environment="DISPLAY=:0"
ExecStart=/home/pi/pypboy/venv/bin/python /home/pi/pypboy/main.py
Restart=on-failure

[Install]
WantedBy=graphical.target
```

Enable and start the service:

```bash
sudo systemctl enable pypboy.service
sudo systemctl start pypboy.service
```

### Method 2: Using autostart (for desktop sessions)

Create an autostart entry:

```bash
mkdir -p ~/.config/autostart
nano ~/.config/autostart/pypboy.desktop
```

Add:

```ini
[Desktop Entry]
Type=Application
Name=Pypboy
Exec=/home/pi/pypboy/venv/bin/python /home/pi/pypboy/main.py
Terminal=false
```

## Troubleshooting

### Issue: pygame not working

Try installing pygame from apt first:

```bash
sudo apt install -y python3-pygame
```

### Issue: No sound

Check ALSA configuration and volume:

```bash
amixer set PCM 100%
speaker-test -t wav -c 2
```

### Issue: Display not working via SSH

Make sure you've set the DISPLAY variable:

```bash
export DISPLAY=:0
```

### Issue: Permission denied for GPIO

Add your user to the gpio group:

```bash
sudo usermod -a -G gpio $USER
```

Log out and back in for changes to take effect.

### Issue: Low frame rate / lag

1. Reduce `frame_per_second` in `settings.py`
2. Close other applications
3. Consider overclocking (see above)
4. Use a lite version of Raspberry Pi OS without desktop environment

## Memory Considerations

The Raspberry Pi 3 has 1GB of RAM. To ensure smooth operation:

1. Close unnecessary applications
2. Consider using Raspberry Pi OS Lite (no desktop)
3. Increase GPU memory in `/boot/config.txt`:

```
gpu_mem=128
```

## Known Limitations on Pi 3

- Map rendering may be slower than on Pi 4/5
- Waveform visualization may cause frame drops
- Large image animations might load slowly
- Some features may benefit from reduced quality settings

## Additional Resources

- [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/)
- [Pygame Documentation](https://www.pygame.org/docs/)
- [Main README](README.md) for general usage instructions

## Support

If you encounter issues specific to Raspberry Pi 3, please check:

1. You're using the correct Python version (3.7+)
2. All system dependencies are installed
3. You have adequate power supply (2.5A minimum)
4. Your SD card has sufficient free space

For general pypboy issues, refer to the main repository issue tracker.
