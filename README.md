# DAMS: Doctor Appointment Management System (Research Version)

A web-based appointment and records system built as the platform for a research study comparing **digital and manual record-keeping in healthcare**. Doctors, patients and staff used the system during the study, and its usage logs, together with validated surveys, provided the data for the analysis.

**Live demo:** [healthappointmentsystem.page.gd](https://healthappointmentsystem.page.gd/)

This repository is the extended research version. It grew out of my earlier course project, [Summer-Project-DAMS](https://github.com/iamnikhil7/Summer-Project-DAMS), which was a simpler hospital booking prototype.

## What changed from the course project

| | Summer-Project-DAMS (2023) | DAMS, research version (2025) |
| --- | --- | --- |
| Purpose | Course project for Sukraraj Tropical Hospital | Platform for a digital vs. manual record-keeping study |
| Portals | Patient booking and doctor portal | Patient booking, doctor portal and **admin portal** |
| Accounts | Doctors added by hand | Doctor self-registration and forgot-password flow |
| Security | MD5 password hashing | Modern password hashing (bcrypt) |
| Setup | No database file included | Full database file with demo data |

## Features

- **Patients** book appointments by choosing a specialization and doctor, and check their booking status with an appointment number.
- **Doctors** sign up, log in, and approve, cancel or search appointments from their dashboard.
- **Admins** manage appointments across doctors and generate reports for any date range.
- **Data for research:** every appointment is stored in one MySQL database, which makes it easy to extract and compare against paper records.

## Built with

PHP (PDO), MySQL, HTML, CSS, Bootstrap and JavaScript.

## Run it locally

1. Install [XAMPP](https://www.apachefriends.org) (Apache, PHP and MySQL).
2. Copy this folder into `xampp/htdocs/`, for example `htdocs/DAMS`.
3. Start Apache and MySQL from the XAMPP control panel.
4. Open [http://localhost/phpmyadmin](http://localhost/phpmyadmin), create a database named `damsmsdb`, and import `damsmsdb.sql`.
5. Visit [http://localhost/DAMS](http://localhost/DAMS).

**Demo logins** (change them before any real use):

| Portal | Email | Password |
| --- | --- | --- |
| Admin | admin@dams.com | Admin@123 |
| Doctor | pra@gmail.com | Doctor@123 |

Database settings are in `includes/dbconnection.php`, `doctor/includes/dbconnection.php` and `admin/includes/dbconnection.php`. They default to a local MySQL user `root` with no password.

## Put it online

Any PHP and MySQL host works, for example InfinityFree (used for the live demo):

1. Create a hosting account and a MySQL database.
2. Upload the project files to the `htdocs` folder with the host's file manager or FTP.
3. Import `damsmsdb.sql` with the host's phpMyAdmin.
4. Update the three `dbconnection.php` files with the host's database name, user and password.

## Research

The study compared this system with paper-based record-keeping, using system usage logs and validated surveys from doctors, patients and staff. It was supervised by Dr. Sushma Dahal, and a manuscript has been submitted to the *Journal of Karnali Academy of Science*.

## Author

**Nikhil Khanal**: research, system design and full-stack development
[LinkedIn](https://www.linkedin.com/in/iamnikhilkhanal7) | [GitHub](https://github.com/iamnikhil7)
