# 📝 To-Do List Application (Python GUI)

A **modern and interactive To-Do List desktop application** built using **Python, Tkinter, MySQL, and Matplotlib**.  
This app helps users efficiently manage daily tasks with real-time progress tracking and a clean dark UI.

---

## 📸 Application Preview

![To-Do List Application Screenshot](screenshot.png)

---

## ✨ Key Features

- ➕ Add new tasks
- ✅ Mark tasks as completed
- 🗑 Delete individual tasks or all tasks
- 🔢 Automatic task numbering
- 📊 Live pie chart showing task completion progress
- 📈 Real-time task statistics
- 💾 Save and load tasks from file
- 🗄 MySQL database integration
- 🎨 Dark theme modern UI
- 🖥 Smooth scrolling task list

---

## 🛠 Technologies Used

- **Python 3**
- **Tkinter** – GUI framework
- **MySQL** – Database
- **Matplotlib** – Pie chart visualization
- **Pillow (PIL)** – Icons & image handling
- **tkcalendar**

---

## 🗃 Database Structure

```sql
CREATE DATABASE db_todolist;

CREATE TABLE task_table (
    id INT AUTO_INCREMENT PRIMARY KEY,
    task_date DATE,
    task_text VARCHAR(255),
    is_done TINYINT DEFAULT 0
);
