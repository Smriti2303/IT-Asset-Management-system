# Asset operations console

[**Launch interactive workbench**](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=assets) · [Original code](https://github.com/Smriti2303/IT-Asset-Management-system/tree/main) · [Portfolio](https://smriti2303.github.io/smriti-portfolio/)

## What it does

Register equipment, allocate or release equipment, record maintenance and repair, search, filter, export CSV.

**Scope:** Browser-based sample workspace. Changes are local to the active session; no production system is connected.

## Visual preview

[![Actual tested application interface](https://raw.githubusercontent.com/Smriti2303/smriti-portfolio/main/demos/lab/screenshots/assets.jpg)](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=assets)

Screenshot captured by the portfolio browser test workflow. Select it to launch the workbench.

## Run locally

No installation is needed for the browser workbench. From the repository root, run:

```bash
python -m http.server 8080
```

Open `http://localhost:8080/workbench/`. Reset sample restores the original fixtures. Toggle Theme to switch light/dark appearance. CSV exports neutralize spreadsheet formula prefixes.

```bash
node --test workbench/test.cjs
```

The tests cover shared data-processing functions. Responsive, interactive checks run in the [portfolio repository](https://github.com/Smriti2303/smriti-portfolio/actions).

## Original project documentation (archive)

# IT Asset Management System

## Overview
This **IT Asset Management System** is designed to help businesses streamline their asset management process. The system tracks the lifecycle of IT assets, from procurement to allocation and maintenance. With features like **asset categorization**, **user role management**, and **complaint tracking**, this project aims to simplify asset management and improve operational efficiency.

## Features
- **Asset Tracking**: Keep a detailed record of IT assets including purchase details, allocation status, and maintenance schedules.
- **Role-Based Access**: User roles with different levels of access ensure data security and controlled operations.
- **Complaints Section**: Employees can log asset-related complaints for timely resolutions.
- **Employee Management**: Manage and track employees and their assigned assets.
- **Category Management**: Organize assets by categories such as laptops, software, networking hardware, etc.
  
## Technologies Used
- **Frontend**: HTML, CSS, **Bootstrap** for responsive design.
- **Backend**: **PHP** for server-side scripting.
- **Database**: **Oracle 21c Express Edition**, managed via **Oracle SQL Developer**.
- **Server**: **XAMPP** for local server setup.
- **IDE**: **VS Code** for development.

## Installation

### Prerequisites
- **XAMPP** or any other web server with PHP support
- **Oracle 21c Express Edition** installed
- **Oracle SQL Developer** for database management
- **VS Code** for code editing

### Steps to Run the Project Locally
1. Clone this repository:
   ```bash
   git clone https://github.com/Smriti2303/IT-Asset-Management-system.git
cd IT-Asset-Management-system
```

Legacy PHP/Oracle application setup (requires a compatible Oracle connection and environment; the linked browser workbench is independent):

Setup the database:
Import the SQL scripts (database.sql) into Oracle SQL Developer to create the necessary tables.
Configure the server:
Place the project files in the htdocs folder of XAMPP (or equivalent web server directory).
Make sure XAMPP is running with PHP and MySQL/Oracle server.
Access the application:
Open your browser and navigate to http://localhost/IT-Asset-Management-System/.
Features Walkthrough
1. User Authentication
Login page where admins and employees can access the system based on their roles.
2. Asset Management
Admins can add, update, and delete IT assets in the system.
3. Complaint Management
Employees can submit complaints related to their assigned assets, while admins can review and resolve them.
4. Reports and Data Visualization
Admins can view detailed reports and data related to asset allocations, purchases, and complaints.
Contributing
If you'd like to contribute, feel free to fork this repository and submit a pull request. Please make sure your changes align with the project objectives and maintain high coding standards.


## Interactive acceptance walkthrough

[Open the live workbench](https://smriti2303.github.io/smriti-portfolio/demos/lab/?project=assets) · [Run the portfolio's live QA checks](https://smriti2303.github.io/smriti-portfolio/qa/index.html)

Bulk-register equipment using a validated CSV, block duplicate IDs, allocate/release equipment, and export inventory and lifecycle events.

The browser workbench uses synthetic data and simulates the listed workflows; it does not connect to production services or perform real transactions. Run `node --test workbench/test.cjs` to verify the shared local data-processing engine.
