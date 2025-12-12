# Simple Python To-Do List (Enhanced Version)

[![Python Version](https://img.shields.io/badge/python-3.6%2B-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A simple and beginner-friendly command-line To-Do List application built in Python. This enhanced version includes persistent storage, priority management, and formatted table display—developed as part of an open-source computing course project.

## 🎯 Project Overview

This project transforms a basic task list into a practical productivity tool with real-world features like persistent data storage and priority-based task organization. Perfect for learning Python fundamentals, file I/O, and open-source collaboration workflows.

**Original Repository:** [Simple-Python-To-Do-List](https://github.com/[original-author]/Simple-Python-To-Do-List)  
**Enhanced Version:** [imkaushal10/Simple-Python-To-Do-List](https://github.com/imkaushal10/Simple-Python-To-Do-List)

## ✨ Features

### Core Functionality
- ✅ **Add Tasks** — Create new tasks with descriptive names
- ✅ **Remove Tasks** — Delete tasks by selecting their index number
- ✅ **Mark as Completed** — Track task completion status
- ✅ **View All Tasks** — Display tasks in an organized table format

### Enhanced Features (New in This Version)
- 💾 **Persistent Storage** — Tasks automatically save to `tasks.json` and reload on startup
- 🎯 **Priority System** — Assign priority levels (High, Medium, Low) to organize urgent tasks
- 📊 **Formatted Display** — Clean tabular output using the `tabulate` library
- 🛡️ **Error Handling** — Graceful handling of invalid inputs and file errors
- 🏗️ **Object-Oriented Design** — Clean class structure for easy maintenance and extension

## 📋 Requirements

- **Python 3.6 or higher**
- **tabulate library** — For formatted table display

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/imkaushal10/Simple-Python-To-Do-List.git
cd Simple-Python-To-Do-List
```

### 2. Install Dependencies

```bash
pip install tabulate
```

### 3. Run the Application

```bash
python todo.py
```

## 📖 Usage Guide

### Main Menu

When you run the application, you'll see this menu:

``` bash
--- To-Do List Menu ---
1. Add Task
2. Remove Task
3. Mark Task as Completed
4. View Tasks
5. Exit
Enter your choice:
```

### Adding a Task with Priority

``` bash
Enter your choice: 1
Enter the task: Complete project documentation
Select Priority:
  1. High
  2. Medium
  3. Low
Enter priority choice (1-3): 1
Task 'Complete project documentation' with priority 'High' added!
```

### Viewing Your Tasks

``` bash
Enter your choice: 4

Index  Task                            Priority    Status
-----  ------------------------------  ----------  ---------
1      Complete project documentation  High        Pending
2      Buy groceries                   Medium      Completed
3      Call dentist                    Low         Pending
```

### Marking Tasks as Completed

``` bash
Enter your choice: 3
Current Tasks:
Index  Task                            Priority    Status
-----  ------------------------------  ----------  ---------
1      Complete project documentation  High        Pending
2      Buy groceries                   Medium      Completed

Enter task number to mark as completed: 1
Task marked as completed!
```

### Removing Tasks

``` bash
Enter your choice: 2
Enter task number to remove: 2
Task removed successfully!
```

## 📁 Project Structure

``` bash
Simple-Python-To-Do-List/
├── todo.py              # Main application file (TodoApp class and logic)
├── tasks.json           # Persistent storage file (auto-generated)
├── README.md            # This file
├── MISSION.md           # Project mission statement and goals
├── TESTING.md           # Testing documentation and procedures
├── LICENSE              # Project license
└── .gitignore           # Git ignore configuration
```

## 🧪 Testing

We use manual testing procedures. To run basic tests:

1. **Add Task Test**: Create a task and verify it appears in the list
2. **Priority Test**: Add tasks with different priorities and verify display
3. **Completion Test**: Mark a task complete and verify status change
4. **Persistence Test**: Exit and restart the program, verify tasks remain
5. **Edge Cases**: Test invalid inputs, empty lists, and corrupted files
.

## 👥 Team Contributions

This enhanced version was developed by **Team 1** for an Open-Source Computing course:

### Kaushal Bhattarai
- Implemented JSON persistence (save/load functionality)
- Designed and developed the priority system
- Refactored code into object-oriented structure
- Updated documentation (README, MISSION.md)
- Managed Git workflow and pull requests

### Abdul Wasey
- Comprehensive manual testing and bug identification
- UI/UX improvements and error message enhancements
- Code reviews and refactoring suggestions
- Created testing documentation
- Contributed to project reports and presentations

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Note**: This project was developed as part of an Open-Source Computing course to demonstrate collaborative development practices, version control workflows, and software documentation skills.

