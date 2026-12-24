# HomeZ

An online shop for home appliances, written in PHP and MySQL by a team of five at TAR UMT as coursework.

## What it does

- **Customers:** browse and search products, keep wishlists, manage a cart, check out with Stripe, write reviews, collect points and vouchers, and see order history
- **Accounts:** registration, login, profile, address book, and password reset by e-mail
- **Admin:** manage products, orders and users, and view reports, with separate super admin and product admin roles

## My part

I built **user management**: registration and login, sessions and role checks, customer profiles, and the password reset flow.

## Stack

PHP 8, MySQL through PDO, plain JavaScript and CSS, Stripe Checkout, PHPMailer and Google reCAPTCHA.

## Run it

Needs PHP 8.0+, MySQL or MariaDB, and [Composer](https://getcomposer.org).

1. Get the code and install the two libraries. The code expects them in `project/app/lib/vendor`.

   ```bash
   git clone https://github.com/chunjie0213-ai/homez-ecommerce.git
   cd homez-ecommerce
   composer require --working-dir=project/app/lib stripe/stripe-php phpmailer/phpmailer
   ```

2. Import the sample data. This creates a database called `homez`.

   ```bash
   mysql -u root -p < database/homez.sql
   ```

3. Create your settings file, then fill in the database login. Use **test** keys only for Stripe.

   ```bash
   cp project/app/config.sample.php project/app/config.php
   ```

   Pages load without Stripe, SMTP or reCAPTCHA keys, but checkout, e-mail and the enquiry form need them. `config.php` is ignored by Git.

4. Start the site.

   ```bash
   php -S localhost:8000 -t project/app
   ```

   Open http://localhost:8000.

### Sign in to the admin pages

The sample accounts have no published passwords. Set one on your local copy:

```bash
HASH=$(php -r "echo sha1('choose-a-local-password');")
mysql -u root -p homez -e "UPDATE user SET password='$HASH' WHERE email='admin@gmail.com';"
```

Then open http://localhost:8000/admin/login.php?secret=123456. That value is a fixed demo gate in `project/app/admin/login.php`, not a security control.

## Known limits

This is coursework for local use. Do not put it online as it is:

- Passwords are stored as unsalted SHA-1. A real site should use `password_hash()` and `password_verify()`.
- The admin gate value is written in the source code.
- There are no automated tests.

The people, addresses and phone numbers in `database/homez.sql` are placeholders.
