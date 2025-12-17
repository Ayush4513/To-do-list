# 📅 Daily Timetable Manager

A beautiful and modern web-based task management application built with Flask and vanilla JavaScript. Perfect for organizing your daily tasks and managing your timetable.

![Flask](https://img.shields.io/badge/Flask-3.1.2-000000?style=flat&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## ✨ Features

- ✅ **Add Tasks**: Quickly add new tasks to your daily timetable
- ✅ **Mark Complete**: Check off completed tasks with a single click
- ✅ **Delete Tasks**: Remove tasks you no longer need
- ✅ **Task Counter**: See total tasks and completed count at a glance
- ✅ **Modern UI**: Beautiful gradient design with smooth animations
- ✅ **Responsive Design**: Works perfectly on desktop and mobile devices
- ✅ **Real-time Updates**: Instant synchronization with the backend API
- ✅ **RESTful API**: Clean API endpoints for task management

## 🛠️ Tech Stack

- **Backend**: Flask (Python)
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Architecture**: RESTful API with single-page application

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Python 3.7 or higher
- pip (Python package installer)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/to-do-list.git
   cd to-do-list
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   
   **Windows:**
   ```bash
   venv\Scripts\activate
   ```
   
   **Mac/Linux:**
   ```bash
   source venv/bin/activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 🎯 Usage

1. **Start the Flask server**
   ```bash
   python app.py
   ```

2. **Open your browser**
   Navigate to: `http://127.0.0.1:5001`

3. **Start managing your tasks!**
   - Type a task in the input field and click "Add Task" or press Enter
   - Check the checkbox to mark tasks as complete
   - Click "Delete" to remove tasks

## 📡 API Endpoints

The application provides the following RESTful API endpoints:

### GET `/tasks`
Get all tasks
- **Response**: `200 OK`
- **Body**: Array of task objects
```json
[
  {
    "id": 1,
    "title": "Learn Flask",
    "completed": false
  }
]
```

### POST `/tasks`
Create a new task
- **Request Body**:
```json
{
  "title": "New Task",
  "completed": false
}
```
- **Response**: `201 Created`
- **Body**: Created task object

### PUT `/tasks/<task_id>`
Update a task
- **Request Body**:
```json
{
  "title": "Updated Task",
  "completed": true
}
```
- **Response**: `200 OK`
- **Body**: Updated task object

### DELETE `/tasks/<task_id>`
Delete a task
- **Response**: `200 OK`
- **Body**: `{"message": "Task deleted"}`

## 📁 Project Structure

```
to-do-list/
│
├── app.py                 # Flask backend application
├── requirements.txt       # Python dependencies
├── .gitignore            # Git ignore file
├── README.md             # Project documentation
│
├── templates/
│   └── index.html        # Frontend HTML with CSS and JavaScript
│
└── venv/                 # Virtual environment (not in git)
```

## 🎨 Features in Detail

### Frontend
- **Modern Design**: Gradient backgrounds, smooth animations, and hover effects
- **User-Friendly**: Intuitive interface with clear visual feedback
- **Responsive**: Adapts to different screen sizes
- **Notifications**: Success and error messages for user actions

### Backend
- **RESTful API**: Clean and standard API design
- **Error Handling**: Proper error responses for invalid requests
- **In-Memory Storage**: Simple task storage (can be extended to database)

## 🔧 Configuration

You can modify the server configuration in `app.py`:

```python
app.run(host='127.0.0.1', port=5001, debug=True)
```

- **host**: Change to `'0.0.0.0'` to allow access from other devices on your network
- **port**: Change to any available port (default: 5001)
- **debug**: Set to `False` in production

## 🚧 Future Improvements

- [ ] Database integration (SQLite/PostgreSQL)
- [ ] User authentication
- [ ] Task categories and tags
- [ ] Due dates and reminders
- [ ] Task priority levels
- [ ] Search and filter functionality
- [ ] Export tasks to CSV/JSON
- [ ] Dark mode toggle

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit pull requests.

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

Created with ❤️ for daily task management

---

**Note**: This project uses in-memory storage, so tasks will be lost when the server restarts. For persistent storage, consider integrating a database.

