# To-Do List Web Application

A clean, responsive to-do list application built with vanilla HTML, CSS, and JavaScript. Features task management, filtering, statistics, and persistent storage using LocalStorage.

## Features

### Core Functionality
- ✅ Add new tasks
- ✅ Mark tasks as completed
- ✅ Delete individual tasks
- ✅ Persistent storage (tasks saved after page refresh)
- ✅ Mobile-responsive design

### Extra Features
- 📊 Real-time task statistics (Total, Pending, Completed)
- 🔍 Filter tasks by status (All, Pending, Completed)
- 🧹 Clear all completed tasks at once
- 🎨 Smooth animations and transitions
- ⌨️ Keyboard support (press Enter to add task)

## How It Works

### HTML Structure (`index.html`)
The HTML file provides the skeleton of the application:
- **Header**: App title and subtitle
- **Input Section**: Text input and "Add Task" button
- **Filter Section**: Three filter buttons (All, Pending, Completed)
- **Stats Section**: Displays task counts
- **Task List**: Dynamic container for tasks (populated by JavaScript)
- **Action Buttons**: "Clear Completed" button

### Styling (`style.css`)
The CSS provides a modern, clean interface:
- **Gradient Background**: Purple gradient for visual appeal
- **Card Design**: White container with shadow for depth
- **Responsive Layout**: Adapts to mobile screens (breakpoints at 600px and 400px)
- **Animations**: Slide-in effect for new tasks
- **Hover Effects**: Interactive feedback on buttons and tasks
- **Custom Scrollbar**: Styled scrollbar for task list
- **Color Scheme**: Purple primary color (#667eea) with complementary accents

### JavaScript Functionality (`script.js`)

#### Data Structure
Tasks are stored as objects with the following properties:
```javascript
{
    id: 1643723456789,        // Unique timestamp
    text: "Buy groceries",     // Task description
    completed: false,          // Completion status
    createdAt: "2024-01-31"   // ISO date string
}
```

#### Key Functions

1. **`addTask()`**
   - Validates input (prevents empty tasks)
   - Creates new task object with unique ID
   - Adds to tasks array
   - Saves to localStorage
   - Re-renders the list

2. **`toggleTask(id)`**
   - Finds task by ID
   - Toggles completed status
   - Updates storage and UI

3. **`deleteTask(id)`**
   - Filters out task with matching ID
   - Updates storage and re-renders

4. **`renderTasks()`**
   - Filters tasks based on active filter (all/pending/completed)
   - Clears current list
   - Creates DOM elements for each task
   - Shows empty state message when no tasks match filter

5. **`updateStats()`**
   - Calculates total, pending, and completed counts
   - Updates stat displays
   - Enables/disables "Clear Completed" button

6. **`saveTasksToStorage()` & `loadTasksFromStorage()`**
   - Saves: Converts tasks array to JSON string and stores in localStorage
   - Loads: Retrieves JSON from localStorage and parses back to array

#### LocalStorage Implementation
- **Key**: `'todoTasks'`
- **Format**: JSON string of tasks array
- **Persistence**: Data survives page refreshes and browser sessions
- **Auto-save**: Triggered after every task modification

#### Event Handling
- **Add Button**: Click event to add task
- **Enter Key**: Keypress event on input field
- **Filter Buttons**: Click events to change filter view
- **Checkboxes**: Change events to toggle completion
- **Delete Buttons**: Click events to remove tasks
- **Clear Completed**: Click event with confirmation dialog

## File Structure
```
todo-app/
├── index.html      # Main HTML structure
├── style.css       # All styling and responsive design
├── script.js       # All JavaScript logic
└── README.md       # This file
```

## Usage

1. **Open `index.html`** in any modern web browser
2. **Add tasks** by typing in the input field and clicking "Add Task" or pressing Enter
3. **Complete tasks** by clicking the checkbox
4. **Delete tasks** by clicking the "Delete" button
5. **Filter tasks** using the All/Pending/Completed buttons
6. **Clear completed** tasks using the bottom button

## Browser Compatibility

Works in all modern browsers that support:
- ES6 JavaScript
- LocalStorage API
- CSS Flexbox
- CSS Grid (for responsive layout)

Tested on:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Technical Highlights

1. **Vanilla JavaScript**: No frameworks or libraries required
2. **Separation of Concerns**: HTML, CSS, and JS in separate files
3. **Event Delegation**: Efficient event handling
4. **Data Persistence**: LocalStorage integration
5. **Responsive Design**: Mobile-first approach
6. **Accessibility**: Semantic HTML and keyboard support
7. **Clean Code**: Well-commented and organized

## Future Enhancements (Optional)

- Due dates for tasks
- Priority levels (high, medium, low)
- Task categories/tags
- Search functionality
- Edit existing tasks
- Drag-and-drop reordering
- Dark mode toggle
- Export/import tasks

---

**Built with ❤️ using vanilla HTML, CSS, and JavaScript**
