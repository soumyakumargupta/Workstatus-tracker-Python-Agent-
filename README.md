# Work Status Agent

![Python](https://img.shields.io/badge/Python-3.7%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)

A Python application designed to monitor user activity, detect timezone changes, and monitor system status including battery level and internet connectivity. The application runs multiple monitoring tasks concurrently using threads.

---

## ✨ Features

### 🖱️ Activity Monitoring
- Tracks mouse and keyboard activity to determine if the user is active or inactive
- Captures screenshots at regular intervals (default: 60 seconds)
- Optional screenshot blurring for privacy
- Configurable inactivity threshold (default: 5 seconds)

### 🌍 Timezone Monitoring
- Monitors changes in the system timezone
- Logs detected timezone changes with timestamps
- Cross-platform support (Windows, Linux, macOS)

### 🔋 System Status Monitoring
- Checks for low battery levels (<20%) and logs warnings
- Monitors internet connectivity and logs connection/disconnection events
- Real-time status logging

---

## 📋 Requirements

- Python 3.7 or higher
- Operating System: Windows, Linux, or macOS

### Dependencies

| Package | Purpose |
|---------|---------|
| `pynput` | Mouse and keyboard activity monitoring |
| `Pillow` | Screenshot capture and image processing |
| `psutil` | System resource monitoring (battery) |
| `requests` | Internet connectivity checking |

---

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/soumyakumargupta/Workstatus-tracker-Python-Agent-.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd Workstatus-tracker-Python-Agent-
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## 💻 Usage

### Running the Application

Start all monitoring services with a single command:

```bash
python main.py
```

### Output

| Output Type | Location | Description |
|-------------|----------|-------------|
| Screenshots | `screenshots/` | Captured screenshots saved as PNG files |
| Timezone Logs | `log.txt` | Records all timezone changes |
| Status Logs | `status_log.txt` | Battery and internet status events |

---

## 📁 Project Structure

```
Python-Agent-Project/
├── main.py                 # Entry point - starts all monitoring threads
├── activity_tracker.py     # User activity detection & screenshot capture
├── timezone_manager.py     # Timezone change monitoring
├── status_monitor.py       # Battery & internet status monitoring
├── requirements.txt        # Python dependencies
├── .gitignore              # Git ignore rules
├── README.md               # Project documentation
├── log.txt                 # Timezone change logs (generated)
├── status_log.txt          # Status logs (generated)
└── screenshots/            # Screenshot storage (generated)
```

---

## ⚙️ Configuration

You can customize the following parameters in the respective files:

### activity_tracker.py

| Parameter | Default | Description |
|-----------|---------|-------------|
| `capture_screenshots` | `True` | Enable/disable screenshot capture |
| `blur_screenshots` | `False` | Apply Gaussian blur to screenshots |
| `screenshot_interval` | `60` | Seconds between screenshots |
| `inactive_time_threshold` | `5` | Seconds before marking user as inactive |

### status_monitor.py

| Parameter | Default | Description |
|-----------|---------|-------------|
| `battery_check_interval` | `60` | Seconds between battery checks |
| `internet_check_interval` | `1` | Seconds between connectivity checks |

---

## 🛠️ How It Works

The application uses Python's `threading` module to run three concurrent monitoring services:

1. **Activity Thread** - Listens for mouse/keyboard events and captures periodic screenshots
2. **Timezone Thread** - Polls system timezone every 5 seconds for changes
3. **Status Thread** - Monitors battery level and internet connectivity

All threads run as daemons and are managed by the main process.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues and pull requests.
