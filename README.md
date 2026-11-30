# Lab #5b: Server-Side Scripting (PHP) – CRUD Form

## Student Information
* **Name:** NurulHuda Afiqah Binti Elmy
* **Matric Number:** CI250050
* **Course:** Bachelor of Computer Science (Web Technology) with Honours
* **Year of Study:** Year 2
* **Section:** S3
* **Address:** Kuala Lumpur, Malaysia

## Project Structure
* `db.php` – Connects PHP to the `Lab_5b` MySQL database.
* `auth.php` – Checks active session authentication to block unauthenticated access.
* `register.php` – Displays the user registration form and inserts new records into `users`.
* `login.php` – Authenticates users by matric and password, starting a session on success.
* `logout.php` – Destroys the active session and redirects to `login.php`.
* `users.php` – Displays `matric`, `name`, and `role` (`Level`) with `Update` and `Delete` actions.
* `update.php` – Updates a selected user's `name` and access level (`role`).
* `delete.php` – Deletes a selected user record from `users`.

## How to Run Locally
1. Start **Apache** and **MySQL** from the **XAMPP Control Panel**.
2. Create the `Lab_5b` database and `users` table in **phpMyAdmin**.
3. Place the project folder inside `C:\xampp\htdocs\lab_5b`.
4. Open a browser and visit:
   * `http://localhost/Lab_5b/register.php`
   * `http://localhost/Lab_5b/login.php`
   * `http://localhost/Lab_5b/users.php`
