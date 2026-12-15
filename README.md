# Cafe Shop Management System

A Windows Forms desktop application for running a small cafe: product catalogue, cashier accounts, order taking, payments, printable receipts and a sales dashboard. It is backed by Microsoft SQL Server. The application is branded **"SoftBite Management System"** in its user interface.

![C#](https://img.shields.io/badge/language-C%23-239120)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4)
![Windows Forms](https://img.shields.io/badge/UI-Windows%20Forms-0078D6)
![SQL Server](https://img.shields.io/badge/database-SQL%20Server-CC2927)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)

## Overview

The application has two roles, each with its own portal:

- **Admin**: manages cashier accounts and the product catalogue, and views business statistics.
- **Cashier**: takes customer orders, accepts payments, prints receipts and views past transactions.

Anyone can register from the start screen. New registrations get the `Cashier` role with status `Approval` and cannot sign in until an admin sets their status to `Active`.

## Features

**Authentication**
- Sign in with username and password. Only accounts with `Active` status can sign in.
- Users are sent to the Admin or Cashier portal according to their role.
- Self-registration with password confirmation and an 8-character minimum length.

**Admin portal**
- **Dashboard**: number of active cashiers, total customers, today's income and total income.
- **Add Cashier**: add, update and delete users, set their role (Admin/Cashier) and status (Active/Inactive/Approval), and upload a profile image.
- **Add Products**: add, update and soft-delete products. Each product has an ID, name, type (Meal/Drinks), stock, price, status (Available/Unavailable) and an image.
- **Customers**: a list of completed transactions.

**Cashier portal**
- **Dashboard** and **Add Products**: the same views the admin has.
- **Order**:
  - Browse the menu of available products and filter by type and product ID.
  - Add items with a quantity, or remove them.
  - See the running total, enter the amount tendered and calculate the change.
  - Pay for the order, which records a customer transaction.
  - Print the receipt using the built-in print preview.
- **Customers**: transaction history showing customer ID, total price, amount paid, change and date.

## Tech Stack

| Component     | Technology                                      |
|---------------|-------------------------------------------------|
| Language      | C#                                              |
| UI            | Windows Forms (main forms + `UserControl` panels) |
| Framework     | .NET Framework 4.7.2                            |
| Database      | Microsoft SQL Server (e.g. SQL Server Express)  |
| Data access   | ADO.NET (`System.Data.SqlClient`)               |
| IDE           | Visual Studio 2019 or later                     |

## Project Structure

```
CafeShopManagementSystem/
├── CafeShopManagementSystem.sln
└── CafeShopManagementSystem/
    ├── Program.cs                  # Entry point (starts the login form)
    ├── Form1.cs                    # Login form
    ├── RegisterForm.cs             # Registration form
    ├── AdminMainForm.cs            # Admin portal shell
    ├── CashierMainForm.cs          # Cashier portal shell
    ├── AdminDashboardForm.cs       # Dashboard (UserControl)
    ├── AdminAddUsers.cs            # User management (UserControl)
    ├── AdminAddProducts.cs         # Product management (UserControl)
    ├── CashierOrderForm.cs         # Order / payment / receipt (UserControl)
    ├── CashierCustomersForm.cs     # Transaction history (UserControl)
    ├── *Data.cs                    # Data classes that load rows from the database
    ├── App.config                  # Connection string "CafeShopDBConnection"
    ├── Assets/                     # UI images and icons
    ├── Product_Directory/          # Sample product images
    └── User_Directory/             # Sample user profile images
```

## Getting Started

### Prerequisites

- Windows
- Visual Studio 2019 or later with the **.NET desktop development** workload
- .NET Framework 4.7.2 Developer Pack
- Microsoft SQL Server (Express or Developer edition) and SQL Server Management Studio (optional)

### 1. Clone the repository

```bash
git clone https://github.com/epsilonnotpstu/CafeShopManagementSystem.git
```

### 2. Create the database

The repository has no SQL script. The schema below is inferred from the queries in the source code. Adjust names and types if needed.

```sql
CREATE DATABASE CafeShopDB;
GO
USE CafeShopDB;
GO

CREATE TABLE users (
    id            INT IDENTITY(1,1) PRIMARY KEY,
    username      VARCHAR(100) NOT NULL,
    password      VARCHAR(100) NOT NULL,
    profile_image VARCHAR(MAX) NULL,
    role          VARCHAR(50)  NOT NULL,   -- 'Admin' or 'Cashier'
    status        VARCHAR(50)  NOT NULL,   -- 'Active', 'Inactive' or 'Approval'
    date_reg      DATE NULL
);

CREATE TABLE products (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    prod_id     VARCHAR(50)  NOT NULL,
    prod_name   VARCHAR(100) NOT NULL,
    prod_type   VARCHAR(50)  NOT NULL,     -- 'Meal' or 'Drinks'
    prod_stock  INT          NOT NULL,
    prod_price  FLOAT        NOT NULL,
    prod_status VARCHAR(50)  NOT NULL,     -- 'Available' or 'Unavailable'
    prod_image  VARCHAR(MAX) NULL,
    date_insert DATE NULL,
    date_update DATE NULL,
    date_delete DATE NULL                  -- set on (soft) delete
);

CREATE TABLE orders (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    customer_id INT          NOT NULL,
    prod_id     VARCHAR(50)  NOT NULL,
    prod_name   VARCHAR(100) NOT NULL,
    prod_type   VARCHAR(50)  NOT NULL,
    qty         INT          NOT NULL,
    prod_price  FLOAT        NOT NULL,
    order_date  DATE NULL
);

CREATE TABLE customers (
    id          INT IDENTITY(1,1) PRIMARY KEY,
    customer_id INT   NOT NULL,
    total_price FLOAT NOT NULL,
    amount      FLOAT NOT NULL,
    change      FLOAT NOT NULL,
    date        DATE  NULL
);

-- An initial admin account is needed, because self-registered users are cashiers awaiting approval
INSERT INTO users (username, password, profile_image, role, status, date_reg)
VALUES ('admin', '<choose-a-password>', '', 'Admin', 'Active', GETDATE());
```

### 3. Configure the connection string

The connection string is defined in **two places**, and both must point to the same database:

1. `CafeShopManagementSystem/App.config`, the `CafeShopDBConnection` entry. The login, registration, dashboard, user and product forms read it.
2. Hard-coded `SqlConnection` strings in `AdminAddUsersData.cs`, `AdminAddProductsData.cs`, `CashierOrderFormProdData.cs`, `CashierOrdersData.cs`, `CustomersData.cs` and `CashierOrderForm.cs`.

In both places, set `Data Source` to your SQL Server instance (for example `.\SQLEXPRESS` or `(localdb)\MSSQLLocalDB`) and `Initial Catalog` to your database name (for example `CafeShopDB`).

### 4. Build and run

1. Open `CafeShopManagementSystem.sln` in Visual Studio.
2. Build the solution (**Build > Build Solution**).
3. Run it with **F5**. The login form opens first.

## Usage

1. Sign in with the admin account you created.
2. Open **Add Products** and add menu items with images, then open **Add Cashier** to create cashiers or approve registered ones.
3. Sign in as a cashier, open **Order**, add items, enter the amount received and click **PAY**. Click **RECEIPT** to preview and print the receipt.
4. The **Dashboard** shows income and counts. **Customers** lists past transactions.

> **Note:** Passwords are stored and compared as plain text. This project is for learning and should not be used in production without adding password hashing.

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, commit your changes and open a pull request. For larger changes, please open an issue first to discuss them.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Md. Afridi Alom Pranto**
Patuakhali Science and Technology University (PSTU), Bangladesh
GitHub: [@epsilonnotpstu](https://github.com/epsilonnotpstu)
