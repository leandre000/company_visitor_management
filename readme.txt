# 📋 Company Visitor Management System

## 🌟 Overview
The **Company Visitor Management System** is a web-based application built with **PHP** and **MySQL** to streamline visitor tracking and management for organizations. Designed for security teams and receptionists, it provides an efficient way to record, monitor, and manage visitor data, ensuring enhanced security and compliance. This system replaces manual logbooks with a digital solution, offering a user-friendly interface and robust features for modern workplaces. 🚀

## ✨ Key Features
- 📝 **Visitor Registration**: Capture visitor details (name, phone, email, purpose) with optional webcam photo capture.
- 🕒 **Check-In/Check-Out Tracking**: Log entry and exit times for accurate visitor monitoring.
- 🔔 **Real-Time Notifications**: Send email or SMS notifications to hosts upon visitor arrival.
- 🔍 **Search Functionality**: Search visitors by name or phone number for quick access.
- 📊 **Dashboard & Reports**: View visitor statistics and generate date-wise reports.
- 🏢 **Department Management**: Manage departments to assign visitors to specific hosts.
- 🔒 **Role-Based Access**: Admin and staff roles with restricted permissions for staff.
- 🖨️ **Badge Generation**: Create customizable visitor badges with QR codes or barcodes.
- 📸 **Webcam Integration**: Capture visitor photos during check-in for enhanced security.
- 🔐 **Data Security**: Encrypted database transactions and role-based access control.
- 📱 **Responsive UI**: Bootstrap-based interface for seamless use on desktop and mobile.

## 🛠️ Prerequisites
- ☕ **PHP 7.4** or later
- 🗄️ **MySQL 5.7** or later
- 📦 **Apache** or **Nginx** web server
- 🌐 **Composer** (optional, for dependency management)
- 🐳 **Docker** (optional, for containerized deployment)
- 🌍 **Modern browser** (Chrome, Firefox, Edge)

## 🚀 Installation

### Backend Setup (PHP & MySQL)
1. **Clone the Repository** 📂
   ```bash
   git clone https://github.com/yourusername/company-visitor-management.git
   cd company-visitor-management
   ```

2. **Configure Database** 🗄️
   - Open phpMyAdmin or your preferred MySQL client.
   - Create a database named `cvms_db`.
   - Import the provided `cvms_db.sql` file from the `database` folder.
   - Update `config/db.php` with your database credentials:
     ```php
     <?php
     define('DB_HOST', 'localhost');
     define('DB_USER', 'your_username');
     define('DB_PASS', 'your_password');
     define('DB_NAME', 'cvms_db');
     ?>
     ```

3. **Install Dependencies** 📦
   - If using Composer, run:
     ```bash
     composer install
     ```
   - Ensure required PHP extensions (e.g., `mysqli`, `gd` for webcam) are enabled.

4. **Set Up Web Server**
   - Copy the project folder to your web server’s root directory (e.g., `htdocs` for XAMPP or `www` for WAMP).
   - Ensure the server has write permissions for the `uploads` folder (for visitor photos).

5. **Run the Application** 🏃
   - Start Apache and MySQL via XAMPP/WAMP or your server.
   - Access the app at `http://localhost/company-visitor-management`.


## 🎮 Usage
1. **Admin Login** 🔐
   - Navigate to `http://localhost/company-visitor-management`.
   - Use default credentials (update in production):
     - **Username**: admin
     - **Password**: admin123

2. **Manage Visitors** 📝
   - Add new visitors via the "Add Visitor" form, including details and optional photo.
   - Record check-in/check-out times in the "Manage Visitors" section.
   - Search for visitors by name or phone number.

3. **Manage Departments** 🏢
   - Add or delete departments to organize visitor assignments.

4. **Generate Reports** 📊
   - View visitor statistics on the dashboard.
   - Export date-wise visitor reports in CSV or PDF format.

5. **Key Endpoints** 📡
   - **Visitor List**: `GET /api/visitors`
   - **Add Visitor**: `POST /api/visitors/add`
     ```json
     {
       "name": "John Doe",
       "phone": "1234567890",
       "email": "john@example.com",
       "purpose": "Meeting",
       "department_id": 1
     }
     ```
   - **Health Check**: `GET /health`

## 📂 Project Structure
```
company-visitor-management/
├── config/
│   ├── db.php              # Database configuration ⚙️
├── css/                    # Stylesheets (Bootstrap, custom CSS) 🎨
├── js/                     # JavaScript (jQuery, Webcam.js) 🛠️
├── uploads/                # Visitor photos storage 📸
├── src/
│   ├── controllers/        # Request handling logic ⚙️
│   ├── models/             # Database models (Visitor, Department) 📋
│   ├── views/              # UI templates (PHP/HTML) 📄
├── database/
│   ├── cvms_db.sql         # Database schema 🗄️
├── index.php               # Entry point 🌐
├── README.md               # This file 📄
├── composer.json           # PHP dependencies (optional) 📦
```

## 🤝 Contributing
We welcome contributions! To get started:
1. 🍴 Fork the repository.
2. 🌿 Create a branch: `git checkout -b feature/your-feature`.
3. ✍️ Commit changes: `git commit -m "Add your feature"`.
4. 🚀 Push branch: `git push origin feature/your-feature`.
5. 📬 Open a pull request.

Please follow coding standards and include tests for new features.

---

🌍 Streamline visitor management with ease! Happy coding! 🚀
