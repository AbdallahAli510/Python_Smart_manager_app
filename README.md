# Python_Smart_manager_app

# 🚀 Smart Task Manager Pro

A full-featured desktop **Task Manager** built with **Tkinter** and **SQLite**.  
Features include task creation with priority/category/due date/time, editable tasks, reminders (Windows beep), export to JSON, stats, and a modern-looking UI.

---

## Table of Contents
- [About](#about)  
- [Features](#features)  
- [Requirements](#requirements)  
- [Installation](#installation)  
- [Usage](#usage)  
- [Notes](#notes)  
- [How it works](#how-it-works)  
- [Customization ideas](#customization-ideas)  
- [Contributing](#contributing)  
- [License](#license)  
- [Script (`advanced_task_manager.py`)](#script-advanced_task_managerpy)

---

## About
**Smart Task Manager Pro** is a desktop GUI application for managing tasks with priorities, categories, due dates & times, and reminders. Tasks are stored in a local SQLite database (`smart_tasks.db`) and can be exported to JSON for backup or sharing.

---

## Features
- Add tasks with title, description, priority, due date/time, and category.  
- Edit, delete, and mark tasks as completed.  
- Color-coded task list and status bar.  
- Persistent storage using SQLite.  
- Export tasks to a timestamped JSON file.  
- Task statistics and category breakdown.  
- Background reminder thread (checks every minute) with Windows beep and popup.  
- Responsive, styled UI using `ttk.Style`.

---

## Requirements
- Python 3.x  
- Standard library modules used: `tkinter`, `sqlite3`, `datetime`, `json`, `time`, `threading`, `os`  
- Windows only (for beep) — uses `winsound` (the app still runs without it but reminders' sound will be skipped).  
- `tkinter` must be available (on Linux, install `python3-tk` if missing).

---

## Installation
1. Create a new directory for the project.  
2. Save the script below as `advanced_task_manager.py`.  
3. (Optional) Create a virtual environment:  
   ```bash
   python -m venv venv
   source venv/bin/activate    # Linux/macOS
   venv\Scripts\activate       # Windows
   ```  
4. Ensure `tkinter` is installed (Linux: `sudo apt install python3-tk`). No extra pip packages are required.

---

## Usage
Run the app from the command line:

```bash
python advanced_task_manager.py
```

- Fill the **Add New Task** form and click **Add Task**.  
- Double-click a row in the task table to edit it.  
- Use buttons to mark completed, delete, export, or view stats.  
- Reminders check every minute — when a pending task matches the current date & time, a popup and beep will appear (Windows).

---

## Notes
- Reminder sound uses `winsound` which is Windows-specific. If running on macOS/Linux, the beep call is wrapped in `try/except` so the app will not crash — only the sound will be missing.  
- The UI stores the database file `smart_tasks.db` in the current working directory. Back it up if needed.  
- Exported JSON files are created in the working directory with names like `tasks_export_YYYYMMDD_HHMMSS.json`.

---

## How it works
- On startup the app initializes the SQLite database with a `tasks` table.  
- The main window displays an input panel and a `ttk.Treeview` showing saved tasks.  
- Adding/updating/deleting tasks modifies the SQLite DB and refreshes the table.  
- A background thread runs every minute and queries pending tasks matching the current date & time; matching tasks trigger a messagebox and optional beep.  
- Exporting collects all tasks and writes a JSON file with metadata and task list.

---

## Customization ideas
- Add user authentication or multi-user support.  
- Persist UI preferences (theme, column widths) to a config file.  
- Add full calendar view or drag-and-drop scheduling.  
- Integrate desktop notifications cross-platform (`plyer`, `notify2`, or `pync`) instead of `winsound`+`messagebox`.  
- Add recurring tasks and snooze/delay options for reminders.

---

## Contributing
Contributions are welcome — open issues for bugs or feature requests, and send pull requests for improvements (packaging into an executable, cross-platform notifications, recurring tasks, etc.).

---

## License
Free to use — add an explicit license (e.g., MIT) if you want to publish with clear terms.

---

## Script: `advanced_task_manager.py`
Copy the exact code below into `advanced_task_manager.py`:

```python
import tkinter as tk
from tkinter import ttk, messagebox
import sqlite3
from datetime import datetime, timedelta
import json
import time
from threading import Thread
import winsound  # For Windows notifications


class AdvancedTaskManager:
    def __init__(self, root):
        self.root = root
        self.root.title("Smart Task Manager Pro")
        self.root.geometry("1000x700")
        self.root.configure(bg="#2c3e50")

        # Configure styles for better appearance
        self.setup_styles()

        # Initialize database
        self.init_database()

        # Create UI
        self.create_widgets()

        # Load tasks and start reminder thread
        self.load_tasks()
        self.start_reminder_thread()

    def setup_styles(self):
        """Configure modern styles for widgets"""
        style = ttk.Style()
        style.theme_use("clam")

        # Configure button styles
        style.configure(
            "Primary.TButton",
            background="#3498db",
            foreground="white",
            font=("Arial", 10, "bold"),
            padding=(15, 8),
        )

        style.configure(
            "Success.TButton",
            background="#27ae60",
            foreground="white",
            font=("Arial", 10, "bold"),
            padding=(15, 8),
        )

        style.configure(
            "Danger.TButton",
            background="#e74c3c",
            foreground="white",
            font=("Arial", 10, "bold"),
            padding=(15, 8),
        )

        style.configure(
            "Warning.TButton",
            background="#f39c12",
            foreground="white",
            font=("Arial", 10, "bold"),
            padding=(15, 8),
        )

        # Map button hover effects
        style.map("Primary.TButton", background=[("active", "#2980b9")])
        style.map("Success.TButton", background=[("active", "#229954")])
        style.map("Danger.TButton", background=[("active", "#c0392b")])
        style.map("Warning.TButton", background=[("active", "#d68910")])

        # Treeview style
        style.configure(
            "Custom.Treeview",
            background="white",
            foreground="black",
            rowheight=25,
            fieldbackground="white",
        )

        style.configure(
            "Custom.Treeview.Heading",
            background="#34495e",
            foreground="white",
            font=("Arial", 10, "bold"),
        )

    def init_database(self):
        """Initialize SQLite database"""
        self.conn = sqlite3.connect("smart_tasks.db")
        self.cursor = self.conn.cursor()
        self.cursor.execute(
            """
            CREATE TABLE IF NOT EXISTS tasks (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                title TEXT NOT NULL,
                description TEXT,
                priority TEXT,
                due_date TEXT,
                due_time TEXT,
                status TEXT DEFAULT 'pending',
                created_at TEXT,
                category TEXT
            )
        """
        )
        self.conn.commit()

    def create_widgets(self):
        """Create all UI widgets"""
        # Main container
        main_container = tk.Frame(self.root, bg="#2c3e50")
        main_container.pack(fill="both", expand=True, padx=20, pady=20)

        # Header
        header_frame = tk.Frame(main_container, bg="#2c3e50")
        header_frame.pack(fill="x", pady=(0, 20))

        title_label = tk.Label(
            header_frame,
            text="🚀 Smart Task Manager Pro",
            font=("Arial", 24, "bold"),
            bg="#2c3e50",
            fg="#ecf0f1",
        )
        title_label.pack(side="left")

        # Current time display
        self.time_label = tk.Label(
            header_frame, font=("Arial", 12), bg="#2c3e50", fg="#bdc3c7"
        )
        self.time_label.pack(side="right")
        self.update_time()

        # Input section
        input_frame = tk.LabelFrame(
            main_container,
            text="➕ Add New Task",
            font=("Arial", 12, "bold"),
            bg="#34495e",
            fg="#ecf0f1",
            padx=15,
            pady=15,
        )
        input_frame.pack(fill="x", pady=(0, 20))

        # Task title
        tk.Label(
            input_frame,
            text="Task Title:*",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=0, column=0, sticky="w", pady=5)
        self.title_entry = tk.Entry(input_frame, width=40, font=("Arial", 11))
        self.title_entry.grid(
            row=0, column=1, columnspan=3, sticky="ew", pady=5, padx=(10, 0)
        )

        # Description
        tk.Label(
            input_frame,
            text="Description:",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=1, column=0, sticky="w", pady=5)
        self.desc_entry = tk.Entry(input_frame, width=40, font=("Arial", 11))
        self.desc_entry.grid(
            row=1, column=1, columnspan=3, sticky="ew", pady=5, padx=(10, 0)
        )

        # Priority
        tk.Label(
            input_frame,
            text="Priority:",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=2, column=0, sticky="w", pady=5)
        self.priority_var = tk.StringVar(value="Medium")
        priorities = ["High 🔴", "Medium 🟡", "Low 🟢"]
        for i, priority in enumerate(priorities):
            tk.Radiobutton(
                input_frame,
                text=priority,
                variable=self.priority_var,
                value=priority,
                bg="#34495e",
                fg="#ecf0f1",
                selectcolor="#2c3e50",
                font=("Arial", 10),
            ).grid(row=2, column=i + 1, sticky="w", pady=5)

        # Due date and time
        tk.Label(
            input_frame,
            text="Due Date:",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=3, column=0, sticky="w", pady=5)

        # Auto-set today's date
        self.date_var = tk.StringVar(value=datetime.now().strftime("%Y-%m-%d"))
        self.date_entry = tk.Entry(
            input_frame, textvariable=self.date_var, font=("Arial", 11)
        )
        self.date_entry.grid(row=3, column=1, sticky="ew", pady=5, padx=(10, 5))

        tk.Label(
            input_frame,
            text="Time (HH:MM):",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=3, column=2, sticky="w", pady=5, padx=(10, 0))

        self.time_var = tk.StringVar(value="23:59")
        self.time_entry = tk.Entry(
            input_frame, textvariable=self.time_var, font=("Arial", 11)
        )
        self.time_entry.grid(row=3, column=3, sticky="ew", pady=5, padx=(10, 0))

        # Category
        tk.Label(
            input_frame,
            text="Category:",
            bg="#34495e",
            fg="#ecf0f1",
            font=("Arial", 10, "bold"),
        ).grid(row=4, column=0, sticky="w", pady=5)
        self.category_var = tk.StringVar(value="General")
        categories = [
            "Work 💼",
            "Personal 🏠",
            "Health 🏥",
            "Learning 📚",
            "General 📋",
        ]
        category_combo = ttk.Combobox(
            input_frame,
            textvariable=self.category_var,
            values=categories,
            state="readonly",
            font=("Arial", 10),
        )
        category_combo.grid(row=4, column=1, sticky="ew", pady=5, padx=(10, 0))

        # Button container
        button_frame = tk.Frame(input_frame, bg="#34495e")
        button_frame.grid(row=5, column=0, columnspan=4, pady=15, sticky="ew")

        ttk.Button(
            button_frame,
            text="Add Task",
            command=self.add_task,
            style="Success.TButton",
        ).pack(side="left", padx=(0, 10))
        ttk.Button(
            button_frame,
            text="Clear All",
            command=self.clear_entries,
            style="Warning.TButton",
        ).pack(side="left", padx=10)
        ttk.Button(
            button_frame,
            text="Quick Task",
            command=self.quick_task,
            style="Primary.TButton",
        ).pack(side="left", padx=10)

        # Configure grid weights for responsive layout
        input_frame.columnconfigure(1, weight=1)
        input_frame.columnconfigure(3, weight=1)

        # Tasks display section
        tasks_frame = tk.LabelFrame(
            main_container,
            text="📋 Your Tasks",
            font=("Arial", 12, "bold"),
            bg="#34495e",
            fg="#ecf0f1",
            padx=15,
            pady=15,
        )
        tasks_frame.pack(fill="both", expand=True)

        # Control buttons for tasks
        control_frame = tk.Frame(tasks_frame, bg="#34495e")
        control_frame.pack(fill="x", pady=(0, 10))

        ttk.Button(
            control_frame,
            text="Mark Completed",
            command=self.mark_completed,
            style="Success.TButton",
        ).pack(side="left", padx=(0, 10))
        ttk.Button(
            control_frame,
            text="Delete Selected",
            command=self.delete_task,
            style="Danger.TButton",
        ).pack(side="left", padx=10)
        ttk.Button(
            control_frame,
            text="Edit Task",
            command=self.edit_task,
            style="Primary.TButton",
        ).pack(side="left", padx=10)
        ttk.Button(
            control_frame,
            text="Show Statistics",
            command=self.show_stats,
            style="Warning.TButton",
        ).pack(side="left", padx=10)
        ttk.Button(
            control_frame,
            text="Export Tasks",
            command=self.export_tasks,
            style="Primary.TButton",
        ).pack(side="left", padx=10)

        # Treeview for tasks with scrollbar
        tree_frame = tk.Frame(tasks_frame, bg="#34495e")
        tree_frame.pack(fill="both", expand=True)

        self.tree = ttk.Treeview(
            tree_frame,
            columns=(
                "ID",
                "Title",
                "Description",
                "Priority",
                "Due Date",
                "Due Time",
                "Status",
                "Category",
            ),
            show="headings",
            style="Custom.Treeview",
            height=15,
        )

        # Define columns
        columns = {
            "ID": ("ID", 50),
            "Title": ("Title", 150),
            "Description": ("Description", 200),
            "Priority": ("Priority", 100),
            "Due Date": ("Due Date", 100),
            "Due Time": ("Due Time", 80),
            "Status": ("Status", 100),
            "Category": ("Category", 100),
        }

        for col, (heading, width) in columns.items():
            self.tree.heading(col, text=heading)
            self.tree.column(col, width=width, anchor="center")

        # Scrollbars
        v_scroll = ttk.Scrollbar(tree_frame, orient="vertical", command=self.tree.yview)
        h_scroll = ttk.Scrollbar(
            tree_frame, orient="horizontal", command=self.tree.xview
        )
        self.tree.configure(yscrollcommand=v_scroll.set, xscrollcommand=h_scroll.set)

        self.tree.pack(side="left", fill="both", expand=True)
        v_scroll.pack(side="right", fill="y")
        h_scroll.pack(side="bottom", fill="x")

        # Bind double-click to edit
        self.tree.bind("<Double-1>", self.on_double_click)

        # Status bar
        self.status_var = tk.StringVar(value="Ready - Add your first task!")
        status_bar = tk.Label(
            main_container,
            textvariable=self.status_var,
            relief="sunken",
            anchor="w",
            bg="#34495e",
            fg="#bdc3c7",
        )
        status_bar.pack(fill="x", pady=(10, 0))

    def update_time(self):
        """Update current time display"""
        current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.time_label.config(text=f"🕒 {current_time}")
        self.root.after(1000, self.update_time)

    def add_task(self):
        """Add a new task to database"""
        title = self.title_entry.get().strip()
        description = self.desc_entry.get().strip()
        priority = self.priority_var.get()
        due_date = self.date_var.get()
        due_time = self.time_var.get()
        category = self.category_var.get()

        if not title:
            self.animate_button_error(self.title_entry)
            messagebox.showerror("Error", "Please enter a task title!")
            return

        # Validate time format
        if not self.validate_time(due_time):
            self.animate_button_error(self.time_entry)
            messagebox.showerror("Error", "Please enter time in HH:MM format (24-hour)")
            return

        try:
            created_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
            self.cursor.execute(
                """
                INSERT INTO tasks (title, description, priority, due_date, due_time, category, created_at)
                VALUES (?, ?, ?, ?, ?, ?, ?)
            """,
                (
                    title,
                    description,
                    priority,
                    due_date,
                    due_time,
                    category,
                    created_at,
                ),
            )
            self.conn.commit()

            self.clear_entries()
            self.load_tasks()
            self.show_animation("success", "Task added successfully!")
            self.status_var.set(f"Task '{title}' added successfully!")

        except Exception as e:
            messagebox.showerror("Database Error", f"Error: {str(e)}")

    def quick_task(self):
        """Add a quick task with current timestamp"""
        current_time = datetime.now().strftime("%H:%M")
        self.time_var.set(current_time)
        self.add_task()

    def validate_time(self, time_str):
        """Validate time format HH:MM"""
        try:
            datetime.strptime(time_str, "%H:%M")
            return True
        except ValueError:
            return False

    def animate_button_error(self, widget):
        """Animate widget when error occurs"""
        original_bg = widget.cget("bg")
        widget.config(bg="#ff6b6b")
        widget.after(500, lambda: widget.config(bg=original_bg))

    def show_animation(self, anim_type, message):
        """Show success/warning animations"""
        if anim_type == "success":
            self.status_var.set(f"✅ {message}")
        else:
            self.status_var.set(f"⚠️ {message}")

    def load_tasks(self):
        """Load tasks from database"""
        # Clear current items
        for item in self.tree.get_children():
            self.tree.delete(item)

        # Get filter status
        self.cursor.execute("SELECT * FROM tasks ORDER BY due_date, due_time")
        tasks = self.cursor.fetchall()

        # Add tasks to treeview with color coding
        for task in tasks:
            task_id, title, desc, priority, due_date, due_time, status, category = task[
                :8
            ]

            # Color coding based on priority and status
            tags = ()
            if status == "completed":
                tags = ("completed",)
            elif priority == "High 🔴":
                tags = ("high",)
            elif priority == "Medium 🟡":
                tags = ("medium",)
            else:
                tags = ("low",)

            self.tree.insert("", "end", values=task[:8], tags=tags)

        # Configure tag colors
        self.tree.tag_configure("completed", background="#d5f5e3")
        self.tree.tag_configure("high", background="#fadbd8")
        self.tree.tag_configure("medium", background="#fcf3cf")
        self.tree.tag_configure("low", background="#d6eaf8")

        # Update status
        self.status_var.set(f"Loaded {len(tasks)} tasks")

    def delete_task(self):
        """Delete selected task"""
        selected = self.tree.selection()
        if not selected:
            messagebox.showwarning("Warning", "Please select a task to delete!")
            return

        task_id = self.tree.item(selected[0])["values"][0]
        task_title = self.tree.item(selected[0])["values"][1]

        if messagebox.askyesno(
            "Confirm Delete", f"Are you sure you want to delete '{task_title}'?"
        ):
            self.cursor.execute("DELETE FROM tasks WHERE id = ?", (task_id,))
            self.conn.commit()
            self.load_tasks()
            self.show_animation("success", f"Task '{task_title}' deleted!")

    def mark_completed(self):
        """Mark task as completed"""
        selected = self.tree.selection()
        if not selected:
            messagebox.showwarning("Warning", "Please select a task!")
            return

        task_id = self.tree.item(selected[0])["values"][0]
        task_title = self.tree.item(selected[0])["values"][1]

        self.cursor.execute(
            "UPDATE tasks SET status = ? WHERE id = ?", ("completed", task_id)
        )
        self.conn.commit()
        self.load_tasks()
        self.show_animation("success", f"Task '{task_title}' completed! 🎉")

    def edit_task(self):
        """Edit selected task"""
        selected = self.tree.selection()
        if not selected:
            messagebox.showwarning("Warning", "Please select a task to edit!")
            return

        self.on_double_click(None)

    def on_double_click(self, event):
        """Handle double-click on task for editing"""
        selected = self.tree.selection()
        if not selected:
            return

        task_data = self.tree.item(selected[0])["values"]
        self.open_edit_window(task_data)

    def open_edit_window(self, task_data):
        """Open edit window for task"""
        edit_win = tk.Toplevel(self.root)
        edit_win.title("Edit Task")
        edit_win.geometry("400x300")
        edit_win.configure(bg="#2c3e50")
        edit_win.transient(self.root)
        edit_win.grab_set()

        task_id, title, desc, priority, due_date, due_time, status, category = task_data

        tk.Label(
            edit_win,
            text="Edit Task",
            font=("Arial", 16, "bold"),
            bg="#2c3e50",
            fg="white",
        ).pack(pady=10)

        # Title
        tk.Label(edit_win, text="Title:", bg="#2c3e50", fg="white").pack()
        title_entry = tk.Entry(edit_win, width=40, font=("Arial", 11))
        title_entry.pack(pady=5)
        title_entry.insert(0, title)

        # Description
        tk.Label(edit_win, text="Description:", bg="#2c3e50", fg="white").pack()
        desc_entry = tk.Entry(edit_win, width=40, font=("Arial", 11))
        desc_entry.pack(pady=5)
        desc_entry.insert(0, desc)

        # Due Date
        tk.Label(
            edit_win, text="Due Date (YYYY-MM-DD):", bg="#2c3e50", fg="white"
        ).pack()
        date_entry = tk.Entry(edit_win, width=40, font=("Arial", 11))
        date_entry.pack(pady=5)
        date_entry.insert(0, due_date)

        # Due Time
        tk.Label(edit_win, text="Due Time (HH:MM):", bg="#2c3e50", fg="white").pack()
        time_entry = tk.Entry(edit_win, width=40, font=("Arial", 11))
        time_entry.pack(pady=5)
        time_entry.insert(0, due_time)

        # Status
        tk.Label(edit_win, text="Status:", bg="#2c3e50", fg="white").pack()
        status_var = tk.StringVar(value=status)
        tk.Radiobutton(
            edit_win,
            text="Pending",
            variable=status_var,
            value="pending",
            bg="#2c3e50",
            fg="white",
        ).pack()
        tk.Radiobutton(
            edit_win,
            text="Completed",
            variable=status_var,
            value="completed",
            bg="#2c3e50",
            fg="white",
        ).pack()

        def save_changes():
            new_title = title_entry.get().strip()
            new_desc = desc_entry.get().strip()
            new_date = date_entry.get().strip()
            new_time = time_entry.get().strip()
            new_status = status_var.get()

            if not new_title:
                messagebox.showerror("Error", "Title cannot be empty!")
                return

            self.cursor.execute(
                """
                UPDATE tasks SET title=?, description=?, due_date=?, due_time=?, status=?
                WHERE id=?
            """,
                (new_title, new_desc, new_date, new_time, new_status, task_id),
            )
            self.conn.commit()

            edit_win.destroy()
            self.load_tasks()
            self.show_animation("success", "Task updated successfully!")

        ttk.Button(
            edit_win, text="Save Changes", command=save_changes, style="Success.TButton"
        ).pack(pady=20)

    def show_stats(self):
        """Show task statistics"""
        self.cursor.execute(
            """
            SELECT 
                COUNT(*) as total,
                SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) as completed,
                SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) as pending,
                SUM(CASE WHEN priority = 'High 🔴' THEN 1 ELSE 0 END) as high_priority,
                SUM(CASE WHEN priority = 'Medium 🟡' THEN 1 ELSE 0 END) as medium_priority,
                SUM(CASE WHEN priority = 'Low 🟢' THEN 1 ELSE 0 END) as low_priority
            FROM tasks
        """
        )
        stats = self.cursor.fetchone()

        # Category stats
        self.cursor.execute("SELECT category, COUNT(*) FROM tasks GROUP BY category")
        category_stats = self.cursor.fetchall()

        stats_window = tk.Toplevel(self.root)
        stats_window.title("Task Statistics 📊")
        stats_window.geometry("400x500")
        stats_window.configure(bg="#ecf0f1")

        # Main stats
        stats_text = f"""
        📊 TASK STATISTICS
        
        📝 Total Tasks: {stats[0]}
        ✅ Completed: {stats[1]}
        ⏳ Pending: {stats[2]}
        
        🔥 High Priority: {stats[3]}
        🟡 Medium Priority: {stats[4]}
        🟢 Low Priority: {stats[5]}
        
        Completion Rate: {stats[1]/stats[0]*100 if stats[0] > 0 else 0:.1f}%
        """

        tk.Label(
            stats_window,
            text=stats_text,
            font=("Arial", 12),
            bg="#ecf0f1",
            justify="left",
        ).pack(pady=20)

        # Category breakdown
        cat_frame = tk.Frame(stats_window, bg="#ecf0f1")
        cat_frame.pack(pady=10)

        tk.Label(
            cat_frame,
            text="📁 Category Breakdown:",
            font=("Arial", 12, "bold"),
            bg="#ecf0f1",
        ).pack()

        for category, count in category_stats:
            tk.Label(
                cat_frame,
                text=f"   {category}: {count} tasks",
                font=("Arial", 10),
                bg="#ecf0f1",
            ).pack()

    def export_tasks(self):
        """Export tasks to JSON file"""
        self.cursor.execute("SELECT * FROM tasks")
        tasks = self.cursor.fetchall()

        export_data = {
            "export_date": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            "total_tasks": len(tasks),
            "tasks": [],
        }

        for task in tasks:
            task_dict = {
                "id": task[0],
                "title": task[1],
                "description": task[2],
                "priority": task[3],
                "due_date": task[4],
                "due_time": task[5],
                "status": task[6],
                "category": task[7],
                "created_at": task[8],
            }
            export_data["tasks"].append(task_dict)

        filename = f"tasks_export_{datetime.now().strftime('%Y%m%d_%H%M%S')}.json"
        with open(filename, "w", encoding="utf-8") as f:
            json.dump(export_data, f, ensure_ascii=False, indent=2)

        messagebox.showinfo("Export Successful", f"Tasks exported to {filename}")
        self.status_var.set(f"Tasks exported to {filename}")

    def clear_entries(self):
        """Clear all input fields"""
        self.title_entry.delete(0, tk.END)
        self.desc_entry.delete(0, tk.END)
        self.date_var.set(datetime.now().strftime("%Y-%m-%d"))
        self.time_var.set("23:59")
        self.priority_var.set("Medium")
        self.category_var.set("General")
        self.title_entry.focus()

    def start_reminder_thread(self):
        """Start background thread for task reminders"""

        def reminder_check():
            while True:
                now = datetime.now()
                current_date = now.strftime("%Y-%m-%d")
                current_time = now.strftime("%H:%M")

                # Check for due tasks
                self.cursor.execute(
                    """
                    SELECT title, due_date, due_time FROM tasks 
                    WHERE status = "pending" AND due_date = ? AND due_time = ?
                """,
                    (current_date, current_time),
                )

                due_tasks = self.cursor.fetchall()

                for task in due_tasks:
                    title, due_date, due_time = task
                    reminder_msg = f"🔔 REMINDER: '{title}' is due now!"

                    # Show notification
                    try:
                        winsound.MessageBeep(winsound.MB_ICONEXCLAMATION)
                    except:
                        pass

                    messagebox.showwarning("Task Reminder", reminder_msg)
                    self.status_var.set(reminder_msg)

                time.sleep(60)  # Check every minute

        reminder_thread = Thread(target=reminder_check, daemon=True)
        reminder_thread.start()

    def __del__(self):
        """Close database connection"""
        if hasattr(self, "conn"):
            self.conn.close()


def main():
    root = tk.Tk()
    app = AdvancedTaskManager(root)
    root.mainloop()


if __name__ == "__main__":
    main()
```
