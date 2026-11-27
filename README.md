# 🔎 Lost & Found Management System

A desktop-based **Lost & Found Management System** developed using Python and Tkinter. The application helps users report lost or found belongings, manage records, search for items, and identify possible matches between lost and found reports.

## 📌 Project Overview

The Lost & Found Management System provides a simple graphical interface to manage lost and found item records. It stores data locally using CSV files and offers features to report items, view records, search, and find possible matches.

## ✨ Features

- **Dashboard** – View total reports, lost items, and found items.
- **Report Lost Item** – Submit details of a lost item.
- **Report Found Item** – Submit details of a found item.
- **View All Records** – Browse all reported items.
- **Search & Filter** – Search records by item name, category, location, or description and filter by lost/found status.
- **Find Possible Matches** – Compare lost and found items using a matching score.
- **View Details** – View complete information about a selected record.
- **Delete Records** – Remove records when required.
- **CSV Storage** – Store records locally in `records.csv`.

## 🛠️ Technologies Used

- Python
- Tkinter
- CSV
- File Handling

## 📊 Matching System

The application uses a rule-based scoring system to identify possible matches:

| Matching Criteria | Score |
|---|---:|
| Exact item name match | 2 |
| Same category | 1 |
| Same location | 1 |
| **Minimum score required** | **2** |

Items with a score of 2 or more are displayed as possible matches.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/gargkritika102/LostNdFound.git
```

### 2. Open the project folder

```bash
cd LostNdFound
```

### 3. Run the application

```bash
python lost_and_found_tkinter.py
```

## 📁 Project Structure

```text
LostNdFound/
│
├── lost_and_found_tkinter.py   # Main application
├── records.csv                 # Data storage file
└── README.md                   # Project documentation
```

## 💡 Future Improvements

- User login and authentication
- Image upload for reported items
- Notifications for possible matches
- Improved matching system
- Database integration

## 👩‍💻 Project

Developed as a student collaborative Python project.

---

⭐ If you find this project useful, feel free to explore it!
