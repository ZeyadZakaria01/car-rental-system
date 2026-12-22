# Car Rental System

A website for renting cars, built with PHP and MySQL. Customers search for a car and reserve it. Admins manage cars, offices and reservations, and view reports.

A university database project by [Eyad Salama](https://github.com/iZarrios), [Zeyad Zakaria](https://github.com/ZeyadZakaria01), [Ahmed Salem](https://github.com/SalemCP) and [Hossam Shaybon](https://github.com/HossamShaybon). This is a fork of the [original repository](https://github.com/iZarrios/car-rental-system). My work was mainly in the back end: the reports, search, offices and reservations.

## Features

**Customers**

- Sign up and log in
- Browse cars and search by their details
- Reserve a car from a chosen office, and pay in cash or from an account balance
- View reservations

**Admins**

- Add, edit and delete cars; add and delete offices
- Search across cars, customers and reservations
- Record the payment for a reservation, and cancel reservations
- Five reports: reservations in a period with car and customer details, cars reserved in a period, car status on a day, reservations of one customer, and daily payments

The [project report](report.pdf) has the database diagrams and screenshots of most pages.

## Run it

You need PHP 8 with the `mysqli` extension, and MySQL or MariaDB. [XAMPP](https://www.apachefriends.org/) includes both.

**1. Get the code.** With XAMPP, do this inside its `htdocs` folder.

```bash
git clone https://github.com/ZeyadZakaria01/car-rental-system.git
```

**2. Create the database and import the sample data.** With XAMPP, start MySQL first. On Windows, use Command Prompt rather than PowerShell, and type `C:\xampp\mysql\bin\mysql` in place of `mysql`.

```bash
mysql -u root -e "CREATE DATABASE car_rental_system"
mysql -u root car_rental_system < car-rental-system/car_rental_system.sql
```

**3. Check the login details** in `core/connection.php`. The default is user `root` with no password. If yours has one, also add `-p` to the commands above.

**4. Open the site.** With XAMPP, start Apache and MySQL, then go to <http://localhost/car-rental-system/>.

Without XAMPP, start PHP from the folder that **contains** `car-rental-system`, not from inside it, then go to <http://localhost:8000/car-rental-system/>:

```bash
php -d output_buffering=4096 -S localhost:8000
```

**5. Become an admin.** Sign up on the site, run this with your email, then log in again:

```sql
UPDATE user SET is_admin = 1 WHERE email = 'you@example.com';
```
