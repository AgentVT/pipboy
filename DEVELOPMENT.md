# Development Guide - PC and Raspberry Pi

This guide explains how to set up parallel development environments: one on your PC for fast testing and iteration, and one on your Raspberry Pi for final deployment.

## Quick Start

**TL;DR:** The codebase automatically detects your platform and applies optimal settings. You can develop on PC and deploy to Pi without changing any code!

## Why Develop on PC?

Developing on a PC offers several advantages:

- **Faster development cycle**: Instant code changes, no SD card swapping
- **Better debugging tools**: Full IDE support, better error messages
- **More processing power**: Test features without performance constraints
- **Easier version control**: Direct git integration

Then deploy to your Raspberry Pi for the authentic experience with physical hardware!

## Platform Detection

The application automatically detects what platform it's running on:

- **PC (Windows/Mac/Linux)**: Uses full performance settings (32 FPS, full waveform)
- **Raspberry Pi 4/5**: Uses full performance settings
- **Raspberry Pi 3**: Automatically applies optimizations (24 FPS, reduced waveform)

You'll see platform detection messages when you start the app:
```
Platform: PC
Running with PC settings: 32 FPS
```

or

```
Detected: Raspberry Pi 3 Model B Rev 1.2
Applying Raspberry Pi 3 performance optimizations...
  - Frame rate: 24 FPS
  - Waveform rate: 32
```

## PC Development Setup

### Windows

#### Prerequisites
1. Python 3.7 or higher: [Download from python.org](https://www.python.org/downloads/)
2. Git: [Download from git-scm.com](https://git-scm.com/)

#### Installation
```bash
# Clone the repository
git clone https://github.com/zapwizard/pypboy.git
cd pypboy

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows CMD:
venv\Scripts\activate.bat
# On Windows PowerShell:
venv\Scripts\Activate.ps1

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

**Note:** On Windows, the GPIO libraries (RPi.GPIO, gpiozero) will fail to install, but that's fine! The code handles this gracefully. You'll see:
```
GPIO UNAVAILABLE (No module named 'RPi')
```

This is expected and won't affect PC development.

#### Running
```bash
python main.py
```

### macOS

#### Prerequisites
```bash
# Install Homebrew if you haven't already
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python 3
brew install python@3.11

# Install SDL2 dependencies (required for pygame)
brew install sdl2 sdl2_image sdl2_mixer sdl2_ttf
```

#### Installation
```bash
# Clone the repository
git clone https://github.com/zapwizard/pypboy.git
cd pypboy

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

#### Running
```bash
python main.py
```

### Linux (Ubuntu/Debian)

#### Prerequisites
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git
sudo apt install -y libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev
```

#### Installation
```bash
# Clone the repository
git clone https://github.com/zapwizard/pypboy.git
cd pypboy

# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

#### Running
```bash
python main.py
```

## Development Workflow

### Recommended Workflow

1. **Develop on PC**
   - Write and test code on your PC
   - Use keyboard controls (F1-F6, arrow keys, etc.)
   - Test all features at full speed
   - Commit changes to git

2. **Test on Pi (optional)**
   - Push changes to GitHub
   - Pull on Raspberry Pi
   - Test with actual hardware/display

3. **Deploy to Pi**
   - Final deployment with physical buttons (if using GPIO)
   - Configure auto-start
   - Enjoy your Pip-Boy!

### File Synchronization Options

#### Option 1: Git (Recommended)
```bash
# On PC - commit and push changes
git add .
git commit -m "Add new feature"
git push

# On Pi - pull changes
git pull
```

#### Option 2: Direct File Transfer (rsync)
```bash
# From PC, sync to Pi
rsync -avz --exclude 'venv' --exclude '__pycache__' \
  /path/to/pypboy/ pi@raspberrypi.local:~/pypboy/
```

#### Option 3: Shared Folder (Samba/NFS)
Set up a network share to your Pi and edit files directly.

## Configuration Differences

### Settings that Auto-Adjust

These settings automatically adjust based on platform (you don't need to change them):

- `frame_per_second`: 32 on PC/Pi4/5, 24 on Pi 3
- `waveform_rate`: 48 on PC/Pi4/5, 32 on Pi 3
- `PI`: Boolean flag (True on Pi, False on PC)
- `PI_MODEL`: String with Pi model or None on PC

### Settings You Might Want to Change

Edit `settings.py` for these common development tweaks:

```python
# Display settings - adjust for your monitor/display
WIDTH = 720
HEIGHT = 720
FULLSCREEN = False  # Set to True on Pi, False for PC development

# Map location - set to your location for testing
MAP_FOCUS = (-71.0594587, 42.3614408)  # Change to your coordinates

# Starting module - useful for testing specific features
STARTER_MODULE = "data"  # Options: "stats", "items", "data", "map", "radio"

# Map caching - use True after first run for faster loading
LOAD_CACHED_MAP = False  # Set to True on Pi for better performance
```

## Testing Checklist

Before deploying to Pi, test these features on PC:

- [ ] All modules load (F1-F6)
- [ ] Navigation works (1-5 keys, arrow keys)
- [ ] Radio plays audio
- [ ] Map renders correctly
- [ ] Settings are saved on exit
- [ ] No Python errors in console

## GPIO Development

You can't test GPIO buttons on PC, but you can:

1. **Keyboard Mapping**: Test features using keyboard (keys are mapped in `ACTIONS` dict in settings.py)
2. **GPIO Simulator**: Create mock GPIO inputs for testing (advanced)
3. **Final Testing**: Test GPIO buttons on actual Pi hardware

### GPIO Button to Keyboard Mapping

Current keyboard controls simulate GPIO buttons:

| Keyboard | Action | GPIO Equivalent |
|----------|--------|-----------------|
| F1 | Stats Module | GPIO 4 |
| F2 | Items Module | GPIO 17 |
| F3 | Data Module | - |
| F4 | Map Module | GPIO 27 |
| F5 | Radio Module | - |
| Up Arrow | Dial Up | GPIO 25 |
| Down Arrow | Dial Down | GPIO 22 |

## Display Resolution

### Development Display

On PC, you can use any resolution. Common options:

```python
# Full HD
WIDTH = 1920
HEIGHT = 1080

# Square (original design)
WIDTH = 720
HEIGHT = 720

# 4:3 ratio
WIDTH = 800
HEIGHT = 600
```

### Production Display (Pi)

For your actual Pip-Boy, use the display resolution that matches your hardware:

```python
WIDTH = 720
HEIGHT = 720
FULLSCREEN = True
```

## Dependencies

### PC-Only Dependencies

These work on PC but may require compilation:
- All dependencies in requirements.txt should work on PC

### Pi-Only Dependencies

These only work on Raspberry Pi:
- `RPi.GPIO`: Hardware GPIO access
- `gpiozero`: Simplified GPIO interface

The app gracefully handles missing GPIO libraries, so you can develop on PC without them.

## Performance Comparison

| Feature | PC | Pi 4/5 | Pi 3 |
|---------|-----|--------|------|
| Frame Rate | 32 FPS | 32 FPS | 24 FPS |
| Waveform | Full | Full | Reduced |
| Map Loading | Fast | Medium | Slower |
| Radio Visualization | Smooth | Smooth | May lag |

## Troubleshooting

### PC Issues

**Issue: pygame not installing on Windows**
```bash
# Try installing from wheels
pip install --upgrade pip wheel
pip install pygame
```

**Issue: Audio not working**
- Check system audio settings
- Make sure audio files exist in `sounds/` directory
- Try reducing audio quality in `main.py`

**Issue: Map not loading**
- Requires internet connection for first load
- Set `LOAD_CACHED_MAP = True` after first run
- Check `MAP_FOCUS` coordinates are valid

### Cross-Platform Issues

**Issue: Different behavior on PC vs Pi**
- Check platform detection output
- Verify `PI` and `PI_MODEL` variables
- Compare settings: print `frame_per_second` and `waveform_rate`

**Issue: Git conflicts between PC and Pi**
```bash
# Don't commit these files:
saved.py        # User settings
map.cache       # Generated map data
__pycache__/    # Python cache
venv/           # Virtual environment
```

Add to `.gitignore`:
```
saved.py
map.cache
__pycache__/
venv/
*.pyc
```

## IDE Recommendations

### VS Code (Recommended)
```bash
# Install Python extension
# Add to .vscode/settings.json:
{
    "python.defaultInterpreterPath": "${workspaceFolder}/venv/bin/python",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true
}
```

### PyCharm
- Open project folder
- Configure Python interpreter to use `venv`
- Enable pygame development

## Remote Development (Advanced)

### Develop on PC, Run on Pi

Use VS Code Remote SSH:

1. Install "Remote - SSH" extension in VS Code
2. Connect to your Pi: `ssh pi@raspberrypi.local`
3. Open pypboy folder on Pi
4. Edit files in VS Code on PC, run on Pi!

This gives you PC editing with Pi execution.

## Contributing

When contributing code:

1. Test on both PC and Pi if possible
2. Don't commit platform-specific settings
3. Use platform detection for platform-specific code
4. Document any platform differences

## Next Steps

- **PC Development**: Start with [main README](README.md)
- **Pi 3 Deployment**: See [RASPBERRY_PI_3.md](RASPBERRY_PI_3.md)
- **Pi 4/5 Deployment**: See [main README](README.md)

## Support

- Platform detection issues: Check `settings.py` lines 305-345
- GPIO issues: See `main.py` lines 14-23
- Performance issues: Adjust `frame_per_second` in settings.py

Happy developing! 🎮
