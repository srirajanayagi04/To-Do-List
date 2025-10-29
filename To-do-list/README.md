# Todo List Application - Task Management System

A comprehensive Spring Boot web application for managing tasks with tags and priority levels. This application helps users organize their tasks efficiently with features like categorization, priority assignment, and status tracking.

## Features

✅ **Task Management**
- Create, update, and delete tasks
- Assign priority levels (Low, Medium, High)
- Track task status (Pending, In Progress, Completed)
- Set due dates for tasks

🏷️ **Tag System**
- Create and manage tags
- Assign multiple tags to tasks
- Filter tasks by tags

👥 **User Management**
- Create and manage user accounts
- Track user information (name, email, contact)
- View user join dates

📊 **Reports & Analytics**
- View pending tasks report
- View completed tasks report
- Task statistics by priority
- Task statistics by status
- Dashboard with key metrics

🔍 **Search & Filter**
- Filter tasks by tag, priority, or status
- Search functionality for quick access
- Combined filtering options

## Tech Stack

- **Backend**: Spring Boot 3.2.0
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **ORM**: Spring Data JPA / Hibernate
- **Build Tool**: Maven
- **Java Version**: 17

## Project Structure

```
com.todoapp
├── controller
│   ├── UserController.java
│   ├── TaskController.java
│   ├── TagController.java
│   ├── ReportController.java
│   └── WebController.java
├── service
│   ├── UserService.java
│   ├── TaskService.java
│   └── TagService.java
├── repository
│   ├── UserRepository.java
│   ├── TaskRepository.java
│   └── TagRepository.java
├── model
│   ├── User.java
│   ├── Task.java
│   ├── Tag.java
│   ├── Priority.java (Enum)
│   └── Status.java (Enum)
├── dto
│   ├── UserDTO.java
│   ├── TaskDTO.java
│   └── TagDTO.java
└── TodoApplication.java
```

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    contact VARCHAR(20),
    join_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Tasks Table
```sql
CREATE TABLE tasks (
    task_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(100) NOT NULL,
    description TEXT,
    priority VARCHAR(20) NOT NULL DEFAULT 'MEDIUM',
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    due_date TIMESTAMP NULL,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);
```

### Tags Table
```sql
CREATE TABLE tags (
    tag_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) NOT NULL UNIQUE,
    description TEXT
);
```

### TaskTags Table (Many-to-Many)
```sql
CREATE TABLE task_tags (
    task_tag_id INT AUTO_INCREMENT PRIMARY KEY,
    task_id INT NOT NULL,
    tag_id INT NOT NULL,
    FOREIGN KEY (task_id) REFERENCES tasks(task_id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(tag_id) ON DELETE CASCADE,
    UNIQUE KEY unique_task_tag (task_id, tag_id)
);
```

## Setup Instructions

### Prerequisites
- Java 17 or higher
- MySQL 5.7 or higher
- Maven 3.6 or higher

### Installation Steps

1. **Clone or Extract the Project**
   ```bash
   cd To-do-list
   ```

2. **Configure MySQL Database**
   - Create a MySQL database (optional - will be auto-created)
   - Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/todoapp_db?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
   spring.datasource.username=root
   spring.datasource.password=root
   ```

3. **Build the Project**
   ```bash
   mvn clean install
   ```

4. **Run the Application**
   ```bash
   mvn spring-boot:run
   ```
   Or:
   ```bash
   java -jar target/todo-list-app-1.0.0.jar
   ```

5. **Access the Application**
   - Open your browser and navigate to: `http://localhost:8080`
   - The application will automatically create the database schema

## REST API Endpoints

### User Endpoints
- `POST /api/users` - Create new user
- `GET /api/users` - Get all users
- `GET /api/users/{id}` - Get user by ID
- `PUT /api/users/{id}` - Update user
- `DELETE /api/users/{id}` - Delete user

### Task Endpoints
- `POST /api/tasks` - Create new task
- `GET /api/tasks` - Get all tasks
- `GET /api/tasks/{id}` - Get task by ID
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task
- `POST /api/tasks/{id}/tags` - Assign tags to task
- `GET /api/tasks/search?tag=&priority=&status=` - Search tasks

### Tag Endpoints
- `POST /api/tags` - Create new tag
- `GET /api/tags` - Get all tags
- `GET /api/tags/{id}` - Get tag by ID
- `PUT /api/tags/{id}` - Update tag
- `DELETE /api/tags/{id}` - Delete tag

### Report Endpoints
- `GET /api/reports/pending-tasks` - Get pending tasks
- `GET /api/reports/completed-tasks` - Get completed tasks

## Frontend Pages

- **Home** (`/`) - Dashboard with statistics
- **Tasks** (`/tasks`) - Manage tasks with create, update, delete, and filter
- **Users** (`/users`) - Manage user accounts
- **Tags** (`/tags`) - Manage tags
- **Reports** (`/reports`) - View reports and analytics

## Usage Examples

### Create a User
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "contact": "1234567890"
  }'
```

### Create a Task
```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "title": "Complete project",
    "description": "Finish the Spring Boot project",
    "priority": "HIGH",
    "status": "IN_PROGRESS",
    "dueDate": "2024-12-31T23:59:59"
  }'
```

### Search Tasks
```bash
curl "http://localhost:8080/api/tasks/search?priority=HIGH&status=PENDING"
```

## Future Enhancements

- 🔐 Role-based authentication (User/Admin)
- 📧 Email reminders for pending tasks
- 📈 Advanced analytics and charts
- 🎯 Kanban board view
- 🔄 Recurring tasks
- 📱 Mobile app
- 🌙 Dark mode
- 🔔 Real-time notifications

## Troubleshooting

### Database Connection Error
- Ensure MySQL is running
- Check database credentials in `application.properties`
- Verify database name and port

### Port Already in Use
- Change port in `application.properties`: `server.port=8081`

### Build Errors
- Clear Maven cache: `mvn clean`
- Ensure Java 17+ is installed: `java -version`

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please refer to the Spring Boot documentation or create an issue in the repository.

---

**Happy Task Managing! 📝✨**

