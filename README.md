# SIMBIS - Hospital Information Management System & Medicine Management Module

SIMBIS (Smart Hospital Information System) is a comprehensive web-based hospital and pharmacy management application. This project features an integrated **Medicine Management Module** designed for seamless inventory lookup, master catalog search, and instant cashier billing workflows.

---

## 🚀 Key Features

### 💊 Medicine Management Module
- **Master Medicine Catalog Integration**: Directly queries `master_medicine` containing over 6,000+ pre-loaded pharmaceutical items and surgical supplies.
- **Fast Live Search & Category Filtering**: Instant search by medicine name, item code, category, or generic composition with server-side pagination.
- **Direct Cashier Billing Integration**: Includes a **`+ Add to Cashier`** workflow that passes selected item code, name, and rate directly to the cashier billing system (`patientbillingstatus_bills.php`).
- **Full CRUD Support**: Add, update, and manage medicine records (`medicines_list.php`, `medicines_add.php`, `medicines_edit.php`, `medicines_delete.php`).

### 🧭 Navigation & User Rights System
- **Dynamic Top Navigation Header**: Configured order (`1.60`) positioned right beside the **Lab** module.
- **Granular Employee Permissions**: Integration with `master_menumain` and `master_employeerights` tables for secure role-based menu visibility.

---

## 🛠️ Tech Stack

- **Backend**: PHP (MySQLi)
- **Database**: MySQL Server (Managed via phpMyAdmin / MySQL Workbench)
- **Frontend**: HTML5, CSS3, JavaScript, Vanilla Web Components
- **Server Environment**: XAMPP (Apache + MariaDB/MySQL)

---

## 📁 Repository Structure

```
simbislive/
│── db/
│   ├── db_connect.php            # Main MySQL database connection
│   └── migrations/               # SQL scripts & table definitions
│── includes/
│   ├── menu1.php                 # Dynamic main menu navigation
│   ├── title1.php                # Top header banner
│   └── alertmessages1.php        # Notification handler
│── medicines_list.php            # Medicine catalog & search view
│── medicines_add.php             # New medicine entry form
│── medicines_edit.php            # Medicine update view
│── medicines_delete.php          # Medicine deletion handler
│── medicinemasterlist.php        # Dashboard overview & inventory stats
│── mainmenu1.php                 # Dashboard main screen
└── README.md                     # Project documentation
```

---

## ⚙️ Database Configuration & Setup

1. **Import Database**:
   Import `bmc_simbis.sql` into MySQL / phpMyAdmin.

2. **Configure Database Connection**:
   Update `db/db_connect.php` with your database credentials:
   ```php
   $host = "localhost";
   $user = "root";
   $password = "";
   $database = "bmc_simbis";
   $port = 3307; // Default XAMPP port or configured port
   ```

3. **User Rights Setup**:
   Ensure user permissions are initialized in `master_employeerights`:
   ```sql
   INSERT INTO master_employeerights (username, mainmenuid) VALUES ('admin', 'MM038');
   ```

---

## 📥 Installation & Running Locally

1. Clone or copy the repository into your local server root directory:
   ```bash
   c:\xampp\htdocs\simbislive
   ```
2. Start **Apache** and **MySQL** services via the XAMPP Control Panel.
3. Access the application in your browser:
   ```
   http://localhost/simbislive/index.php
   ```

---

## 📤 Pushing to GitHub

To push this repository to GitHub, run the following commands in your project terminal:

```bash
git init
git add .
git commit -m "Add SIMBIS Hospital Management System & Medicine Module"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/simbislive.git
git push -u origin main
```

---

## 📄 License
This project is proprietary software created for hospital and clinic management.
