# University LMS

A comprehensive Learning Management System (LMS) built with PHP and MySQL for managing university courses, students, assignments, and grades.

## Features

### **Admin Dashboard**
- Manage courses (create, edit, delete)
- Manage student accounts (create, edit, delete)
- Post announcements
- Create and grade assignments
- View student grades and performance
- Access comprehensive analytics

### **Student Dashboard**
- Enroll in available courses
- View enrolled courses
- Access course materials and resources
- Submit assignments
- Check grades and feedback
- View course schedule
- Manage profile and personal information

### **General Features**
- User authentication (login/register)
- Role-based access control (Admin/Student)
- Secure password handling
- Course assignments and grading system
- User profile management
- Contact form and support pages
- Privacy policy and terms of service

## Tech Stack

- **Backend**: PHP 7.4+
- **Database**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript
- **Server**: Apache (XAMPP)

## Installation

### Prerequisites
- XAMPP installed ([Download](https://www.apachefriends.org/))
- Git installed
- Web browser

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/chamara613/University_LMS.git
   cd University_LMS
   ```

2. **Start XAMPP Services**
   - Open XAMPP Control Panel
   - Start **Apache** and **MySQL**

3. **Create Database**
   - Open `http://localhost/phpmyadmin`
   - Click SQL tab
   - Copy and paste contents of `lms_database.sql`
   - Click Go to execute

4. **Access the Application**
   - Open browser and navigate to `http://localhost/university_lms`
   - You should see the home page

## Usage

### **Admin Login**
- Username: `admin`
- Password: (as per database setup)

### **Student Login**
- Register as a new student
- Or use test student account (if available)

### **Main Features**
- **Admin**: Navigate to `/admin/dashboard.php` after login
- **Student**: Navigate to `/student/dashboard.php` after login

## Project Structure

```
university_lms/
├── index.php                    # Homepage
├── login.php                    # User login
├── register.php                 # Student registration
├── config.php                   # Database configuration
├── lms_database.sql             # Database schema
├── style.css                    # Global styles
├── about.php                    # About page
├── contact.php                  # Contact page
├── admin/                       # Admin panel
│   ├── dashboard.php
│   ├── courses.php
│   ├── students.php
│   ├── assignments.php
│   ├── grades.php
│   └── ...
├── student/                     # Student panel
│   ├── dashboard.php
│   ├── my-courses.php
│   ├── assignments.php
│   ├── grades.php
│   └── ...
└── uploads/                     # File uploads
```

## Database Configuration

Edit `config.php` to change database settings:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'university_lms');
```

## Security Notes

- Passwords are hashed in database
- Input sanitization implemented
- Session-based authentication
- Role-based access control
- HTTPS recommended for production

## File Uploads

- Large files tracked with Git LFS (`.mp4` files)
- Video uploads stored in `/uploads` directory

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.

## Author

- **Chamara** - [GitHub Profile](https://github.com/chamara613)

## Support

For issues or questions, please create an issue in the repository.

---

**Last Updated**: May 2026
