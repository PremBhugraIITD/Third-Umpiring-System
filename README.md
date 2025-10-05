# 🏏 Third Umpiring Decision Review System

A Python-based cricket decision review system that simulates the third umpire's video review process. This application allows users to navigate through cricket video clips at variable speeds in both forward and backward directions, and make official decisions on whether a player is "Out" or "Not Out" with a dramatic reveal sequence.

## 📋 Table of Contents
- [Features](#-features)
- [Demo](#-demo)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Technical Details](#-technical-details)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### Video Playback Controls
- **Fast Forward**: Navigate 25 frames forward per click
- **Slow Forward**: Navigate 2 frames forward per click for precise review
- **Fast Rewind**: Navigate 25 frames backward per click
- **Slow Rewind**: Navigate 2 frames backward per click for frame-by-frame analysis

### Decision System
- **Out Decision**: Display official "Out" verdict with sponsor sequence
- **Not Out Decision**: Display official "Not Out" verdict with sponsor sequence
- **Blinking Decision Pending Indicator**: Visual feedback during video review
- **Sponsor Integration**: Realistic sponsor advertisement display before decision reveal

### User Interface
- Clean and intuitive Tkinter-based GUI
- Real-time video frame display (612x368 resolution)
- Six control buttons for comprehensive video navigation and decision-making
- Professional welcome screen on startup

## 🎬 Demo

The system workflow:
1. **Welcome Screen** - Application launches with welcome image
2. **Video Review** - Use playback controls to review the cricket action
3. **Decision Pending** - Blinking text overlay while reviewing
4. **Make Decision** - Click "Give Out" or "Give Not Out"
5. **Reveal Sequence**:
   - Decision Pending screen (1.5 seconds)
   - Sponsor Advertisement (2.5 seconds)
   - Final Decision Display

## 🔧 Prerequisites

Before running this application, ensure you have Python installed along with the following libraries:

```bash
- Python 3.6 or higher
- tkinter (usually comes pre-installed with Python)
- OpenCV (cv2)
- Pillow (PIL)
- imutils
- threading (standard library)
```

## 📦 Installation

1. **Clone or download this repository**
   ```bash
   git clone <repository-url>
   cd "Third Umpiring System"
   ```

2. **Install required Python packages**
   ```bash
   pip install opencv-python pillow imutils
   ```

3. **Verify directory structure**
   Ensure the following files and folders are present:
   ```
   Third Umpiring System/
   ├── Code.py
   ├── Clip.mp4
   ├── README.md
   └── Images/
       ├── Welcome.jpg
       ├── Pending.jpg
       ├── Sponsor.png
       ├── Out.png
       └── Not Out.png
   ```

4. **Run the application**
   ```bash
   python Code.py
   ```

## 📁 Project Structure

```
Third Umpiring System/
│
├── Code.py                 # Main application code
├── Clip.mp4                # Video clip for review (must be present)
├── README.md               # Project documentation
│
└── Images/                 # Required image assets
    ├── Welcome.jpg         # Initial welcome screen
    ├── Pending.jpg         # Decision pending display
    ├── Sponsor.png         # Sponsor advertisement
    ├── Out.png             # "Out" decision image
    └── Not Out.png         # "Not Out" decision image
```

## 🎮 Usage

### Control Buttons

| Button | Function | Frame Skip |
|--------|----------|------------|
| `<< Previous (fast)` | Fast rewind | -25 frames |
| `<< Previous (slow)` | Slow rewind | -2 frames |
| `Next (fast) >>` | Fast forward | +25 frames |
| `Next (slow) >>` | Slow forward | +2 frames |
| `Give Out` | Declare player out | - |
| `Give Not Out` | Declare player not out | - |

### Step-by-Step Guide

1. **Launch the Application**
   - Run `Code.py` using Python
   - Welcome screen will appear

2. **Review the Video**
   - Click playback buttons to navigate through the clip
   - Use fast buttons for quick navigation
   - Use slow buttons for precise frame-by-frame analysis

3. **Make a Decision**
   - After reviewing, click either:
     - "Give Out" - if you believe the player is out
     - "Give Not Out" - if you believe the player is safe

4. **Watch the Reveal**
   - "Decision Pending" screen appears (1.5s)
   - Sponsor advertisement displays (2.5s)
   - Final decision is revealed

## 🔬 How It Works

### Core Components

#### 1. **Video Capture**
- Uses OpenCV's `VideoCapture` to read `Clip.mp4`
- Supports frame-by-frame navigation using `CAP_PROP_POS_FRAMES`
- Bidirectional seeking for forward and backward playback

#### 2. **Frame Processing Pipeline**
```python
Video Frame → OpenCV Read → BGR to RGB Conversion → 
Resize (612x368) → PIL Image → ImageTk → Tkinter Canvas
```

#### 3. **Threading Architecture**
- Main thread: Handles GUI and user interactions
- Daemon threads: Execute decision reveal sequences without blocking UI
- Ensures smooth user experience during 4-second decision display

#### 4. **Blinking Text Effect**
- Global flag toggles between True/False on each frame update
- Text overlay drawn only when flag is True
- Creates attention-grabbing "Decision Pending" indicator

## 🛠️ Technical Details

### Key Functions

#### `play(speed)`
Controls video playback at different speeds:
- **Parameters**: `speed` (int) - positive for forward, negative for backward
- **Process**: Reads frame, updates position, displays on canvas with blinking text

#### `pending(decision)`
Orchestrates the decision reveal sequence:
- **Parameters**: `decision` (str) - "out" or "not out"
- **Sequence**: Pending → Sponsor → Final Decision
- **Timing**: 1.5s + 2.5s delay for dramatic effect

#### `out()` and `not_out()`
Button callback functions:
- Create daemon threads to run `pending()` asynchronously
- Prevent UI freezing during reveal sequence

### Configuration

```python
SET_WIDTH = 612   # Display width in pixels
SET_HEIGHT = 368  # Display height in pixels
```

### Button Speed Mapping

| Speed Value | Direction | Rate |
|-------------|-----------|------|
| -25 | Backward | Fast |
| -2 | Backward | Slow |
| +2 | Forward | Slow |
| +25 | Forward | Fast |

## 🎨 Customization

### Adding Your Own Video
Replace `Clip.mp4` with your own cricket video clip. Ensure:
- Video is in MP4 format
- Named exactly `Clip.mp4`
- Located in the same directory as `Code.py`

### Customizing Images
Replace images in the `Images/` folder with your own:
- Maintain the same filenames
- Recommended resolution: 612x368 pixels
- Supported formats: PNG, JPG

### Adjusting Speeds
Modify the speed values in button commands:
```python
# Example: Change fast forward to 50 frames
btn = tkinter.Button(window, text="Next (fast) >>", width=50, command=partial(play, 50))
```

### Customizing Timing
Adjust delays in the `pending()` function:
```python
time.sleep(1.5)  # Change pending screen duration
time.sleep(2.5)  # Change sponsor screen duration
```

## 🤝 Contributing

Contributions are welcome! Here are some ideas for enhancements:
- Add audio playback support
- Implement zoom functionality
- Add slow-motion replay with interpolation
- Include multiple camera angles
- Save review sessions
- Add keyboard shortcuts

## 📝 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

**Prem Bhugra**

## 🙏 Acknowledgments

- OpenCV for powerful video processing capabilities
- Tkinter for the GUI framework
- Cricket umpiring systems for inspiration

---

**Note**: This is an educational project demonstrating video processing, GUI development, and threading in Python. It simulates the decision review system used in professional cricket matches.
