# PrintLow

A minimal Python script that prints text to the terminal character by character with a typewriter-style delay.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)

## Features

- Character-by-character stdout rendering using `print(char, end='', flush=True)`
- Timed pause (`0.1` seconds) between characters via `time.sleep`
- Zero external dependencies — uses only the Python standard library

## Tech Stack

- **Language:** Python 3
- **Standard Library:** `time` (`sleep`)

## Project Structure

```text
PrintLow/
├── PrintLow.py
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Arbabpouri/PrintLow.git
   cd PrintLow
   ```

2. Run the script (requires Python 3):

   ```bash
   python3 PrintLow.py
   ```

## Usage

Executing `PrintLow.py` outputs the string `"test"` one character at a time with a `0.1`-second delay between characters.

To change the displayed text or typing speed, update the `text` variable and the `sleep(0.1)` duration in `PrintLow.py`.
