# LAMP Stack

![Stack](https://img.shields.io/badge/stack-LAMP-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Open Source](https://img.shields.io/badge/open--source-yes-brightgreen)

The **LAMP stack** is an open-source software bundle used to build, host, and run dynamic websites and web applications.

## Table of Contents

- [Core Components](#core-components)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Installation (Ubuntu/Debian)](#installation-ubuntudebian)
- [Verify the Setup](#verify-the-setup)
- [Project Structure](#project-structure)
- [Alternatives](#alternatives)
- [Contributing](#contributing)
- [License](#license)

## Core Components

| Letter | Component | Role |
|--------|-----------|------|
| **L** | **Linux** | The operating system that forms the base layer of the server environment. |
| **A** | **Apache** | The HTTP web server that receives browser requests and serves web files. |
| **M** | **MySQL** | The relational database management system used to store and retrieve application data. Alternatives like MariaDB or PostgreSQL are also common. |
| **P** | **PHP** (or Python/Perl) | The server-side scripting language that processes logic, queries the database, and generates dynamic HTML. |

## How It Works

1. A user's browser sends an HTTP request to the server.
2. Apache receives the request on Linux and passes relevant scripts to PHP.
3. PHP executes the code, fetches or writes data in MySQL, and builds the response (such as HTML).
4. Apache sends the finished page back to the browser.

## Architecture

```
┌──────────┐   HTTP request    ┌───────────────────────────────────┐
│ Browser  │ ────────────────▶ │  Linux (OS)                       │
│          │                   │  ┌─────────┐   ┌─────┐   ┌─────┐  │
│          │ ◀──────────────── │  │ Apache  │──▶│ PHP │──▶│MySQL│  │
└──────────┘   HTTP response   │  └─────────┘   └─────┘   └─────┘  │
                               └───────────────────────────────────┘
```

## Installation (Ubuntu/Debian)

### 1. Update packages

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Apache

```bash
sudo apt install apache2 -y
sudo systemctl enable --now apache2
```

### 3. Install MySQL

```bash
sudo apt install mysql-server -y
sudo mysql_secure_installation
```

### 4. Install PHP

```bash
sudo apt install php libapache2-mod-php php-mysql -y
sudo systemctl restart apache2
```

## Verify the Setup

**Apache:** open `http://localhost` in your browser. You should see the Apache default page.

**PHP:** create a test file:

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Visit `http://localhost/info.php`, then remove it:

```bash
sudo rm /var/www/html/info.php
```

**MySQL:**

```bash
sudo mysql -e "SELECT VERSION();"
```

## Project Structure

A typical LAMP project layout:

```
/var/www/html/
├── index.php
├── config/
│   └── database.php
├── includes/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── README.md
```

### Example: Connecting PHP to MySQL

```php
<?php
$conn = new mysqli("localhost", "db_user", "db_password", "db_name");

if ($conn->connect_error) {
    die("Connection failed: " . $conn->connect_error);
}

$result = $conn->query("SELECT * FROM users");
while ($row = $result->fetch_assoc()) {
    echo htmlspecialchars($row["name"]) . "<br>";
}

$conn->close();
?>
```

> **Security tip:** Never commit real credentials. Use environment variables or a config file excluded via `.gitignore`.

## Alternatives

- **Database:** MariaDB, PostgreSQL
- **Language:** Python, Perl
- **Web server:** Nginx (known as the LEMP stack)
- **Other stacks:** MEAN, MERN, WAMP, XAMPP

## Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

## License

This project is licensed under the [MIT License](LICENSE).
