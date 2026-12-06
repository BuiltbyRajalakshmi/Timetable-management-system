# Timetable Management System

A system for managing academic departments, staff, classes and subjects, and for generating weekly class timetables automatically.

## Features

- Manage **departments**, **staff**, **classes** and **subjects**
- Assign a teacher to each subject
- Set theory hours, lab hours and lab duration (consecutive periods) per subject
- Generate a weekly timetable (Monday to Friday, 6 periods per day) for each class
- Place lab sessions in consecutive slots
- Export everything (summary, departments, staff, classes, subjects and class timetables) to Excel

## Sample Data

The included export `TimetableMS_Export.xlsx` contains:

| Item | Count |
|---|---|
| Departments | 4 |
| Staff members | 10 |
| Classes | 6 (bca 1-3, eng 1-3) |
| Subjects | 71 |
| Timetable entries | 180 |

Each class sheet (`TT_bca 1`, `TT_eng 1`, etc.) shows a Mon-Fri grid with these slots:

`10-10:50` | `10:50-11:40` | `12-12:50` | `1:50-2:40` | `2:40-3:30` | `3:30-4`

Lab periods are marked with `LAB` (for example `sc LAB`).

## Project Structure

```
TIMETABLE FINAL/
├── TimetableMS_Export.xlsx   # Exported timetable report
├── seminar img/              # Seminar presentation images (op1.png - op19.png)
└── README.md
```

> Add your source code folders here (for example `src/`, `database/`) once they are included in the repository.

## Getting Started

> Fill in the details below to match your project.

### Requirements

- Programming language / framework: `<your language, e.g. Python 3.x / Java / PHP>`
- Database: `<e.g. MySQL / SQLite>`

### Installation

```bash
git clone https://github.com/YOUR-USERNAME/timetable-management-system.git
cd timetable-management-system
# install dependencies, for example:
# pip install -r requirements.txt
```

### Run

```bash
# command to start the application, for example:
# python main.py
```

## Usage

1. Add departments.
2. Add staff and link them to a department.
3. Add classes for each department and semester.
4. Add subjects with theory hours, lab hours, lab duration and the assigned teacher.
5. Generate the timetable.
6. Export the report to Excel.

## Author

Your Name - [GitHub profile](https://github.com/YOUR-USERNAME)

## License

Choose a license (for example MIT) and add a `LICENSE` file.
