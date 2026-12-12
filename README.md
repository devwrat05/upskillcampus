# upskillcampus

# File Organizer using Python

## Overview

This project was developed as part of the Python Programming Internship conducted by upskill Campus in collaboration with UniConverge Technologies Pvt. Ltd.

The File Organizer automatically organizes files into different folders based on their file extensions. It helps keep folders clean and reduces the manual effort of sorting files.

---

## Features

- Sorts files into folders based on their extension
- Creates the destination folders if they do not exist
- Handles uppercase extensions too (`.JPG` is treated as `.jpg`)
- Does not overwrite a file that already exists in the destination
- Leaves subfolders and unsupported file types where they are
- Prints a message for each file it processes

---

## Technologies Used

- Python 3
- os module
- shutil module

---

## Supported File Types

| Extensions | Folder |
|------------|--------|
| `.jpg`, `.jpeg`, `.png` | Images |
| `.mp4`, `.mkv` | Videos |
| `.pdf`, `.docx`, `.pptx`, `.xlsx` | Documents |
| `.mp3` | Audio |
| `.exe`, `.msi` | Applications |
| `.zip`, `.rar`, `.py`, `.md` | Other Files |

Any other file type is not moved. The program prints `type not supported` for it.

To add a new type, add one line to the `folders` dictionary:

```python
".gif": "Images",
```

---

## How to Run

1. Install [Python 3](https://www.python.org/downloads/). No extra libraries are needed.
2. Download the project:

   ```bash
   git clone https://github.com/devwrat05/upskillcampus.git
   cd upskillcampus
   ```

3. Open `File_Organizer_in_Python.py` and set `path` to the folder you want to organize:

   ```python
   path = r"D:\Project Materials"
   ```

4. Run the program:

   ```bash
   python File_Organizer_in_Python.py
   ```

5. Open the folder to see your files sorted.

> **Note:** Files are moved, not copied, and there is no undo. Try it on a test folder first. Do not set `path` to the project folder itself, or the script will move its own `.py` file and `README.md`.

---

## Project Structure

```
upskillcampus/
├── File_Organizer_in_Python.py
├── InternshipReport_USC_UCT.pdf
├── Devwrat_Week-01.pdf
├── Devwrat_Week-02.pdf
├── Devwrat_Week-03.pdf
├── Devwrat_Week-04.pdf
└── README.md
```

---

## Learning Outcome

This project helped me understand:

- Python basics
- Conditional statements and loops
- Dictionaries
- File handling
- Python modules
- Basic automation using Python

---

## Author

**Devwrat Gupta**

Python Programming Internship

upskill Campus | UniConverge Technologies Pvt. Ltd.
