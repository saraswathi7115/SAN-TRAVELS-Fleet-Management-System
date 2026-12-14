# SAN TRAVELS – Fleet & Travel Operations Management System

## Project Overview

SAN TRAVELS is a web-based Fleet and Travel Operations Management System developed using Python Flask and SQLite. It is designed to simplify and organize the daily operations of a travel business through a centralized platform.

The application allows the administrator to manage vehicles, drivers, customers, trip sheets, payments and expenses. It also provides reports, data exports, database backups and secure administrator authentication with two-factor verification.

## Features

- **Administrator Authentication:** Secure login with password verification and authenticator-based two-factor authentication.
- **Vehicle Management:** Add, view, edit, search and delete vehicle records.
- **Driver Management:** Maintain driver details and vehicle assignments.
- **Customer Management:** Store and manage customer information.
- **Trip Sheet Management:** Maintain trip details, vehicle assignments, driver information and odometer readings.
- **Payment Management:** Record and manage customer payments.
- **Expense Management:** Track business and vehicle-related expenses.
- **Reports:** View summarized trip, payment and expense information with date-based filtering.
- **Backups & Exports:** Download database backups and export records in CSV format.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Web application framework |
| HTML | Page structure |
| CSS | User interface styling |
| JavaScript | Frontend functionality |
| SQLite | Database |
| SQLAlchemy | Database ORM |
| Flask-Login | Authentication management |
| Flask-Bcrypt | Password hashing |
| PyOTP | Two-factor authentication |
| Fernet | Encryption of TOTP secrets |
| Flask-WTF | CSRF protection |
| Flask-Migrate | Database migrations |

## Project Structure

```text
SAN-TRAVELS/
│
├── app.py
├── config.py
├── extensions.py
├── models.py
├── requirements.txt
├── create_admin.py
├── update_database.py
│
├── routes/
│   ├── auth.py
│   ├── vehicles.py
│   ├── drivers.py
│   ├── customers.py
│   ├── tripsheets.py
│   ├── payments.py
│   ├── expenses.py
│   ├── reports.py
│   └── backups.py
│
├── templates/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── services/
│
├── instance/
│
├── .env.example
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/saraswathi7115/SAN-TRAVELS-Fleet-Management-System.git
```

### 2. Open the project directory

```bash
cd SAN-TRAVELS-Fleet-Management-System
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows:

```powershell
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure environment variables

Create a `.env` file using `.env.example` as a reference.

Configure the required values:

- SECRET_KEY
- TOTP_ENCRYPTION_KEY
- DATABASE_URL

Use your own securely generated keys for a fresh installation.

### 7. Initialize the database and administrator

Follow the database setup scripts included in the project and create the administrator account using:

```bash
python create_admin.py
```

For an existing installation, preserve the original database and encryption key instead of creating a new administrator.

### 8. Run the application

```bash
python app.py
```

### 9. Open the application

```text
http://127.0.0.1:5000
```

## Security

- Passwords are stored using Bcrypt hashing.
- Authenticator secrets are encrypted using Fernet.
- Two-factor authentication is implemented using TOTP.
- CSRF protection is enabled.
- Login attempts are rate-limited.
- Protected pages require administrator authentication.

## Future Enhancements

- Automated vehicle document expiry notifications.
- Advanced business analytics and reports.
- Scheduled database backups.
- Cloud deployment.
- Support for additional user roles.

## Author

**SAN TRAVELS – Fleet & Travel Operations Management System**

Developed as an academic project using Python Flask and SQLite.