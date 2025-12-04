# Student Information Management System

A secure blockchain-inspired student information management system with cryptographic signature verification and multi-user authentication.

## 🌟 Features

- **Secure Authentication**: Session-based authentication with unique account IDs and session tokens
- **Cryptographic Security**: 
  - ECDSA (Elliptic Curve Digital Signature Algorithm) using SECP256k1 curve
  - Public/Private key pair generation
  - Digital signature verification for all transactions
- **Student Management**:
  - Add new student records
  - Update existing student information
  - Delete student records
  - View all students or filter by uploaded records
- **Action Verification System**:
  - Two-step verification process for data integrity
  - Unverified actions queue for review
  - Audit trail with transaction IDs
- **User-Friendly Interface**:
  - Modern, responsive web design
  - Real-time search and filtering
  - Interactive forms with validation

## 🛠️ Technology Stack

### Backend
- **Python 3.x**
- **Flask** - Web framework
- **Flask-CORS** - Cross-Origin Resource Sharing support
- **MySQL** - Database management
- **ecdsa** - Cryptographic signature library

### Frontend
- **HTML5/CSS3**
- **JavaScript (ES6+)**
- **Responsive Design**

## 📋 Prerequisites

- Python 3.7 or higher
- MySQL Server 5.7 or higher
- pip (Python package manager)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd student_info
```

### 2. Install Python Dependencies

```bash
pip install flask
pip install flask-cors
pip install mysql-connector-python
pip install ecdsa
```

Or use requirements.txt:

```bash
pip install -r requirements.txt
```

### 3. Database Setup

#### Create Database and Tables

Connect to MySQL and run the following SQL commands:

```sql
-- Create Database
CREATE DATABASE IF NOT EXISTS Students_info;
USE Students_info;

-- Create Accounts Table
-- Stores user account information with authentication details
CREATE TABLE IF NOT EXISTS accounts (
    account_id VARCHAR(255) PRIMARY KEY,      -- Unique identifier for each account
    username VARCHAR(255) NOT NULL UNIQUE,     -- Unique username for login
    password VARCHAR(255) NOT NULL,            -- Hashed password
    session_token VARCHAR(255),                -- Current session token for authentication
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,  -- Account creation timestamp
    last_login TIMESTAMP NULL                  -- Last successful login timestamp
);

-- Create Students Table
-- Main table storing verified student records
CREATE TABLE IF NOT EXISTS students (
    id VARCHAR(255) PRIMARY KEY,               -- Student ID (unique identifier)
    name VARCHAR(255) NOT NULL,                -- Student full name
    course VARCHAR(255) NOT NULL,              -- Course/Program enrolled
    joining_year INT NOT NULL,                 -- Year of joining
    graduated_year INT NOT NULL,               -- Year of graduation
    uploaded_by VARCHAR(255),                  -- Account ID of uploader
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,  -- Record creation timestamp
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,  -- Last update timestamp
    FOREIGN KEY (uploaded_by) REFERENCES accounts(account_id) ON DELETE SET NULL
);

-- Create Action Logs Table
-- Stores all actions (add/update/delete) with verification status
CREATE TABLE IF NOT EXISTS action_logs (
    transaction_id VARCHAR(255) PRIMARY KEY,   -- Unique transaction identifier
    account_id VARCHAR(255) NOT NULL,          -- Account performing the action
    action_type ENUM('add', 'update', 'delete') NOT NULL,  -- Type of action
    message TEXT NOT NULL,                     -- JSON string of student data
    signature TEXT NOT NULL,                   -- Digital signature for verification
    public_key TEXT NOT NULL,                  -- Public key for signature verification
    verified BOOLEAN DEFAULT FALSE,            -- Verification status (0=pending, 1=verified)
    student_id VARCHAR(255),                   -- Reference to student ID (if applicable)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,  -- Action timestamp
    verified_at TIMESTAMP NULL,                -- Verification timestamp
    verified_by VARCHAR(255),                  -- Account ID that verified the action
    FOREIGN KEY (account_id) REFERENCES accounts(account_id) ON DELETE CASCADE,
    FOREIGN KEY (verified_by) REFERENCES accounts(account_id) ON DELETE SET NULL,
    INDEX idx_verified (verified),             -- Index for faster queries on verification status
    INDEX idx_account (account_id),            -- Index for faster queries by account
    INDEX idx_student (student_id)             -- Index for faster queries by student
);

-- Create Indexes for Performance
CREATE INDEX idx_student_name ON students(name);
CREATE INDEX idx_student_course ON students(course);
CREATE INDEX idx_student_uploaded_by ON students(uploaded_by);
```

### 4. Configure Database Connection

Update the database configuration in `simple_app.py`:

```python
mydb = mysql.connector.connect(
    host="localhost",        # Your MySQL host
    user="root",             # Your MySQL username
    password="",             # Your MySQL password
    database="Students_info" # Database name
)
```

## 🎮 Running the Application

### 1. Start the Backend Server

```bash
python simple_app.py
```

The server will start on `http://localhost:8080`

### 2. Access the Web Interface

Open your browser and navigate to:
- Main Page: `http://localhost:8080/`
- Login: `http://localhost:8080/index.html`

## 📁 Project Structure

```
student_info/
│
├── simple_app.py                    # Main Flask application
├── public_and_private_keygen.py     # Cryptographic key generation utility
│
├── templates/                       # HTML templates
│   ├── index.html                   # Login page
│   ├── create_account.html          # Account creation page
│   ├── student_list.html            # View all students
│   ├── action_students.html         # Add/Update/Delete students
│   ├── verify_actions.html          # Verify pending actions
│   └── generate_public_private_keys.html  # Key generation tool
│
└── README.md                        # This file
```

## 🔐 Database Schema Details

### Accounts Table
Manages user authentication and session information.

| Column | Type | Description |
|--------|------|-------------|
| account_id | VARCHAR(255) | Primary key, unique account identifier |
| username | VARCHAR(255) | Unique username for login |
| password | VARCHAR(255) | Hashed password |
| session_token | VARCHAR(255) | Active session token |
| created_at | TIMESTAMP | Account creation time |
| last_login | TIMESTAMP | Last login time |

### Students Table
Stores verified student records.

| Column | Type | Description |
|--------|------|-------------|
| id | VARCHAR(255) | Primary key, student ID |
| name | VARCHAR(255) | Student name |
| course | VARCHAR(255) | Course/Program |
| joining_year | INT | Year of joining |
| graduated_year | INT | Year of graduation |
| uploaded_by | VARCHAR(255) | Foreign key to accounts |
| created_at | TIMESTAMP | Record creation time |
| updated_at | TIMESTAMP | Last update time |

### Action Logs Table
Records all actions with verification status.

| Column | Type | Description |
|--------|------|-------------|
| transaction_id | VARCHAR(255) | Primary key, unique transaction ID |
| account_id | VARCHAR(255) | Foreign key to accounts |
| action_type | ENUM | 'add', 'update', or 'delete' |
| message | TEXT | JSON string of student data |
| signature | TEXT | Digital signature |
| public_key | TEXT | Public key for verification |
| verified | BOOLEAN | Verification status |
| student_id | VARCHAR(255) | Student ID reference |
| created_at | TIMESTAMP | Action timestamp |
| verified_at | TIMESTAMP | Verification timestamp |
| verified_by | VARCHAR(255) | Verifier account ID |

## 🔑 API Endpoints

### Authentication
- `POST /create_account` - Create new user account
- `POST /login` - User login

### Key Management
- `GET /generate_keys` - Generate public/private key pair
- `POST /generate_signature` - Generate signature for message

### Student Operations
- `GET /all_students/<account_id>` - Get all students
- `GET /students_uploaded/<account_id>` - Get students uploaded by user
- `POST /action_log/<account_id>` - Submit new action (add/update/delete)

### Verification
- `GET /unverified_action_log_list/<account_id>` - Get pending actions
- `POST /verify_action/<account_id>` - Verify and apply action

## 🔒 Security Features

### Cryptographic Signatures
- **Algorithm**: ECDSA with SECP256k1 curve (same as Bitcoin)
- **Key Size**: 256-bit private keys
- **Deterministic Signatures**: RFC 6979 compliant

### Authentication Flow
1. User creates account with username/password
2. Login generates unique session token
3. Session token required for all API calls
4. Automatic session validation on each request

### Transaction Verification
1. User submits action with digital signature
2. Action stored as unverified in action_logs
3. Authorized user verifies signature
4. Upon successful verification, changes applied to students table
5. Complete audit trail maintained

## 📝 Usage Guide

### Creating an Account
1. Navigate to Create Account page
2. Enter username and password
3. Account ID automatically generated

### Adding a Student
1. Login to your account
2. Click "Add New Student"
3. Fill in student details
4. Generate or enter public/private keys
5. Generate signature
6. Submit for verification

### Verifying Actions
1. Navigate to "Verify Actions" page
2. Review pending actions
3. Verify signature authenticity
4. Click "Verify & Apply" to approve

### Searching Students
1. Use search bar on Students List page
2. Search by student ID or name
3. Toggle between "All uploads" and "My uploads"

## 🐛 Troubleshooting

### Database Connection Issues
- Verify MySQL is running
- Check database credentials in `simple_app.py`
- Ensure database and tables are created

### CORS Errors
- Check Flask-CORS is installed
- Verify `@cross_origin()` decorator on routes

### Signature Verification Fails
- Ensure private/public key pair matches
- Verify message format is correct JSON
- Check ECDSA library is installed

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

This project is open source and available under the MIT License.

## 👥 Authors

- Kotera Panchajanya Reddy

## 📞 Support

For issues and questions:
- Create an issue in the repository
- Contact: [Your contact information]

## 🔄 Version History

- **v1.0.0** - Initial release
  - Basic CRUD operations
  - Cryptographic signature verification
  - Multi-user authentication
  - Action verification system

## 🚧 Future Enhancements

- [ ] Email verification for accounts
- [ ] Password reset functionality
- [ ] Advanced search and filtering
- [ ] Export data to CSV/PDF
- [ ] Batch student import
- [ ] Role-based access control
- [ ] Blockchain integration for immutable records
- [ ] Mobile responsive improvements
- [ ] API rate limiting
- [ ] Two-factor authentication

---

**Note**: This system uses cryptographic signatures for data integrity. Keep your private keys secure and never share them with anyone.