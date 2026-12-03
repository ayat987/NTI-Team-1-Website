# Course System

A PHP and MySQL-based course management system that provides separate interfaces for administrators, teachers, and students to manage accounts, courses, and enrollments.

## Features

- Home page with platform statistics and available courses.
- Login and registration with multiple roles: administrator, teacher, student, and regular user.
- Separate dashboards for administrators, teachers, and students.
- Add, edit, view, and delete students, teachers, and courses.
- Course enrollment and a dedicated list of courses registered by students.
- Course details, including duration, instructor, description, and images.
- Profile picture and course image uploads.
- Responsive interface built with Bootstrap 5.

## Technologies

- **PHP 8.x**
- **MySQL / MariaDB**
- **HTML5 and CSS3**
- **Bootstrap 5.3**
- **Bootstrap Icons**
- **mysqli**

## Requirements

- PHP 8.0 or newer
- MySQL 8 or MariaDB 10.4 or newer
- A PHP-compatible web server, such as Apache through XAMPP
- phpMyAdmin for database import (optional)

## Installation and Setup

### 1. Copy the Project

Place the project inside the XAMPP `htdocs` directory under the name `Team-1-Website`, for example:

```text
C:\xampp\htdocs\Team-1-Website
```

### 2. Create the Database

1. Start Apache and MySQL from XAMPP.
2. Open phpMyAdmin:

   ```text
   http://localhost/phpmyadmin
   ```

3. Create a database named:

   ```text
   course_system
   ```

4. Import:

   ```text
   course_system.sql
   ```

### 3. Configure the Database Connection

The default database configuration is:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "course_system";
```

If your MariaDB/MySQL credentials differ, update the values in:

- `connect.php`
- `connect2.php`

### 4. Run the Application

Open the application in your browser:

```text
http://localhost/Team-1-Website/
```

> The folder name is important because the project uses `/Team-1-Website/` absolute paths.

## Accounts and Roles

| Role | Main Permissions |
|---|---|
| Admin | View statistics and manage students, teachers, and courses |
| Teacher | View personal information, assigned courses, and related students |
| Student | View a profile, enroll in courses, and view registered courses |
| User | Regular user account with access to public pages |

Student and teacher accounts can be created through the registration page. An administrator account is not created automatically through the standard registration form and must be assigned the `admin` role through the database or an appropriate management interface.

## Project Structure

```text
Team-1-Website/
├── bootstrap/
│   └── assets/
│       ├── css/
│       ├── image/
│       └── uploads/
├── courses/
│   ├── index.php
│   ├── add.php
│   ├── edit.php
│   └── connect.php
├── students/
│   ├── student.php
│   ├── profile.php
│   ├── mycourses.php
│   ├── enroll_course.php
│   └── edit_profile.php
├── teachers/
│   ├── dashboard.php
│   ├── profile.php
│   ├── edit_profile.php
│   └── my_students.php
├── users/
│   ├── profile.php
│   └── edit.php
├── index.php
├── login.php
├── register.php
├── admin_dashboard.php
├── manage_students.php
├── manage_teachers.php
├── manage_courses.php
├── connect.php
├── connect2.php
└── course_system.sql
```

## Database

The main database contains the following tables:

- `users`: User credentials, roles, names, and profile images.
- `students`: Student numbers, class names, and user relationships.
- `teachers`: Teacher phone numbers, subjects, and user relationships.
- `courses`: Course names, descriptions, durations, instructors, and images.
- `enrollments`: Relationships between students and enrolled courses.

## File Uploads

User and course images are stored in directories such as:

```text
bootstrap/assets/uploads/
upload/
courses/
avatars/
```

Make sure the upload directories are writable by the web server.

## Developer Notes

- The project does not currently use a PHP framework or Composer packages.
- Bootstrap dependencies are loaded through local files and CDN references.
- PHP sessions and role checks control access to dashboards and management pages.
- Prepared statements should be used for additional database operations to improve security.