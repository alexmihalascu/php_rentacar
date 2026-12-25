# PHP Rent-a-Car

A car rental management system in plain PHP and MySQL. It covers the cars, rental requests, customer accounts and each customer's rentals.

## Setup

You need [XAMPP](https://www.apachefriends.org) with Apache and MySQL.

1. Clone the repository into the `htdocs` folder of your XAMPP installation:
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/alexmihalascu/php_rentacar.git
   ```
2. Start Apache and MySQL from the XAMPP control panel.
3. In [phpMyAdmin](http://localhost/phpmyadmin), create a database named `InchirieriAuto` and import `inchireri auto baza de date.sql`. If your MySQL login is not `root` with an empty password, change it in `configurare_bd.php`.
4. Open [http://localhost/php_rentacar](http://localhost/php_rentacar).

## License

[MIT](LICENSE)
