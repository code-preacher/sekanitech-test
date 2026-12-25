# Client and Account Record Matching Test

A single-page PHP solution that corrects mismatched client and account records.

## Features

- Choose the two tables from dropdown menus
- Step 1: set `client_acc_no` to `account_acc_no` where `client.client_name` equals `account.client_id`
- Step 2: set `account.client_id` to `client.client_name` where the account numbers match

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/sekanitech-test.git
   ```
3. Create a MySQL database named `oop_6` with the tables the code needs.
4. Set your database host, user and password in `index.php`.
5. Start Apache and MySQL, then open `http://localhost/sekanitech-test/`.

## Notes

- No SQL dump is included, so create the `client` and `account` tables yourself.
