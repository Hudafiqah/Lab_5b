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

## Output Screenshots
### Registration Page
<img width="796" height="403" alt="image" src="https://github.com/user-attachments/assets/1b935881-e525-409a-b5da-501af1e479a0" />

<img width="794" height="401" alt="image" src="https://github.com/user-attachments/assets/38f1c100-1216-4752-9165-2f6d1c713b84" />

<img width="782" height="397" alt="image" src="https://github.com/user-attachments/assets/319dfca1-9e60-4baf-a5b6-ca8a01b963e9" />

<img width="786" height="396" alt="image" src="https://github.com/user-attachments/assets/797f15f8-f5b5-4a56-b73c-9f1fcce92d43" />

### Login Page
<img width="788" height="400" alt="image" src="https://github.com/user-attachments/assets/82d53581-80be-499e-acd4-a96177e112c2" />

<img width="796" height="403" alt="image" src="https://github.com/user-attachments/assets/d31c9bde-5ebc-4cc0-8000-fd3fcc62046f" />

### Users Dashboard
<img width="794" height="405" alt="image" src="https://github.com/user-attachments/assets/f0554850-2dc7-4575-952f-0c2d40f2c4fd" />

### Update User
<img width="789" height="398" alt="image" src="https://github.com/user-attachments/assets/2667187e-1c7b-49f7-a2af-81198bcd2f89" />

<img width="793" height="87" alt="image" src="https://github.com/user-attachments/assets/054d8665-15a9-4c89-b627-7f7a9e3b7633" />

### Delete User
<img width="789" height="336" alt="image" src="https://github.com/user-attachments/assets/f1167b3d-3dff-45dd-9e46-6bbad3f8901d" />

<img width="782" height="302" alt="image" src="https://github.com/user-attachments/assets/68da32d5-b37e-40c1-a5f7-d0e728f69a8b" />

<img width="796" height="289" alt="image" src="https://github.com/user-attachments/assets/d5662bc6-68c4-4554-a755-045597791061" />
