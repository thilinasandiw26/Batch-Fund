# BatchFund – Batch Fund Management System

A web-based batch fund and committee management system built with pure **HTML5, CSS3, vanilla JavaScript, PHP (PDO), and MySQL**. No frameworks, no Composer, and no npm required.

Developed as a **Semester 2 Web Technology** module project.

---

## 1. Key Features

### Coordinator Panel (`coordinator.php`)
- **Dashboard:** Overview cards for registered students, confirmed income, approved expenses, available balance, outstanding contributions, and pending verifications—plus Canvas bar/doughnut charts and recent financial transactions.
- **Student Management:** Add, edit, search, filter by district, activate/deactivate, reset passwords, and delete students (with no payment history). Supports **7-character alphanumeric Index/Reg. No**, **Degree** (`IT`, `ITM`, `AI`), and district selection.
- **Multi-Coordinator & Treasurer Workflows:**
  - Promote active students to coordinators (`users.role = 'coordinator'`) while preserving their student profile so they can switch between the coordinator panel and student view.
  - Appoint a single **Treasurer** to approve/reject expenses created by other coordinators (a treasurer cannot approve their own expense; another coordinator must review it).
  - Coordinators cannot verify their own payments, demote themselves, or be deactivated/reset/deleted while holding coordinator access.
- **Monthly & Special-Event Collections:** Create, edit, close, and reopen collections with deadlines, target amounts (for events), and **mandatory cover images** (1–6 JPG/PNG/WEBP photos per collection). Images are cropped to a 1:1 square and resized to max `800×800 px` in the browser via Canvas (with a server-side GD fallback).
- **Payment Verification:** Review uploaded receipts, mark payments *Under Verification*, approve, or reject with a reason. Uses database transactions and `SELECT … FOR UPDATE` locking.
- **Expense Management:** Record, edit, approve/reject, and delete unapproved expenses with optional invoice/receipt uploads (can be flagged visible to students). Editing an approved expense sends it back to *Pending* when approval is required.
- **Financial Reports:** Filter by date range and collection/event, view collection summaries, expense category breakdowns, payment status counts, print reports, and export CSVs (with formula-injection neutralization).
- **Communication & Logs:** Send individual or bulk email reminders (unpaid, overdue, deadline approaching), manage draft/published announcements, send in-app notifications, and inspect **Email & Audit Logs**.

### Student Portal (`student.php`)
- **Single-Page Dashboard:** Clean, mobile-first layout showing outstanding balance, paid total, and awaiting-verification count.
- **Upcoming Deadlines Grid:** Banner cards for upcoming/overdue collections with cover photos, multi-image preview dialogs, rejection reasons, and quick **Pay / Resubmit** buttons.
- **Payment Submission:** Auto-filled contribution amount, transaction reference validation, and JPG/PNG/WEBP/PDF receipt upload (up to `3 MB`). Rejected payments can be resubmitted with attempt tracking while preserving receipt history.
- **Modal Secondary Views:** Notifications (bell icon), Payment History, Financial Statement (approved expenses and public supporting documents), Announcements, and My Account (change password) all open as in-page dialogs.

---

## 2. Tech Stack

- **Frontend:** HTML5, CSS3 (`style.css`, `dashboard.css`, `login.css`), Vanilla JavaScript (`script.js` with Canvas charts & client-side 1:1 image cropper)
- **Backend:** PHP 8.0+ (PDO, `fileinfo`, `gd` recommended for server-side image resizing)
- **Database:** MySQL / MariaDB (`utf8mb4`)
- **Mail:** Custom SMTP socket client (`STARTTLS` / `SSL` / `AUTH LOGIN`) with PHP `mail()` fallback

---

## 3. Installation (XAMPP)

1. Install **XAMPP** and start **Apache** and **MySQL**.
2. Place the project folder inside `C:\xampp\htdocs\BatchFund` (macOS/Linux: `/opt/lampp/htdocs/BatchFund`).
3. Open **http://localhost/phpmyadmin** → **Import** → select `database/schema.sql` to create the `batchfund` database.
4. Import `database/sample_data.sql` into the `batchfund` database.
   - *Upgrading an existing database?* Do not re-import `schema.sql` (it drops tables). `config.php` also runs `ensure_schema()` automatically on login to add missing multi-coordinator columns and the `event_images` table.
5. Verify database credentials in `config.php` (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`).
6. Ensure `uploads/` is writable by the web server (on Linux: `chmod 775 uploads`).
7. Visit **http://localhost/BatchFund/**.

---

## 4. Configuration (`config.php`)

Key constants:
- **Database:** `DB_HOST` (`127.0.0.1`), `DB_PORT` (`3306`), `DB_NAME` (`batchfund`), `DB_USER` (`root`), `DB_PASS` (`''`)
- **App:** `APP_NAME` (`BatchFund`), `BATCH_NAME`, `CURRENCY` (`Rs.`), `EXPENSE_APPROVAL_REQUIRED` (`true`)
- **Uploads & Images:**
  - `MAX_UPLOAD_BYTES` (`3 MB` for receipts/documents and final uploaded images)
  - `EVENT_IMAGE_LIMIT` (`6` images per collection)
  - `EVENT_IMAGE_SIZE` (`800` px square output)
  - `EVENT_IMAGE_RAW_MAX` (`15 MB` max original file picked before browser resizing)
- **Sessions & Payments:** `SESSION_IDLE_SECONDS` (`7200`), `PAYMENT_INSTRUCTIONS` *(update the bank account details before deploying publicly)*

### SMTP Email Configuration
```php
define('SMTP_HOST', 'smtp.gmail.com');
define('SMTP_PORT', 587);
define('SMTP_SECURE', 'tls'); // 'ssl' for port 465
define('SMTP_USER', 'you@gmail.com');
define('SMTP_PASS', 'your-16-char-app-password');
define('MAIL_FROM', 'you@gmail.com');
define('MAIL_FROM_NAME', 'BatchFund Committee');
```
If `SMTP_HOST` is empty, PHP's `mail()` is used as a fallback and any failures are logged in `email_logs`.

---

## 5. Project Structure

```text
BatchFund/
├── index.php        # Login page (redirects authenticated users)
├── auth.php         # Session management, role guards, login throttling, logout
├── config.php       # DB, SMTP, upload settings, headers, auto-schema check
├── functions.php    # Helpers, SQL wrappers, CSRF, uploads, image cropper, SMTP, layout
├── actions.php      # Centralized POST/GET action router with role & CSRF checks
├── coordinator.php  # Coordinator dashboard & management pages
├── student.php      # Single-page student dashboard with modal dialogs
├── script.js        # Menus, dialogs, validation, 1:1 cropper, toasts, Canvas charts
├── style.css        # Base styles, responsive layout, student dashboard & cropper styles
├── dashboard.css    # White/light-gray top-nav theme (optional override)
├── login.css        # Split-card login page styling
├── logo.png         # Application logo
├── uploads/         # Randomly named receipts, expense docs & collection images (.htaccess protected)
└── database/        # schema.sql, sample_data.sql
```

---

## 6. Database Relationships

`users 1─1 students` · `students 1─N payments N─1 collections` · `payments 1─N payment_receipts` · `collections 1─N event_images` · `collections 1─N expenses (optional)` · `expenses 1─N expense_documents` · `users 1─N notifications` · `students 1─N email_logs` · `users 1─N audit_logs / announcements`.

Key rules:
- `collections` stores both monthly and special-event collections (`kind = 'monthly' | 'event'`). Every collection requires at least one image in `event_images`.
- `payments` enforces unique `(student_id, collection_id)` and `reference_no`. Resubmitting a rejected payment updates the same row (`attempt_no + 1`) and appends a new receipt.
- **Available Balance = Σ approved payments − Σ approved expenses** (`fund_totals()`).

---

## 7. Action Reference (`actions.php`)

All routes require authentication and (for `POST`) a valid `csrf` token.

| Action | Method | Role | Key Parameters |
|---|---|---|---|
| `change_password` | POST | any | `current_password`, `new_password`, `confirm_password` |
| `add_student` | POST | coordinator | `full_name`, `reg_no` (7 chars), `degree`, `email`, `contact_no`, `district` *(default pw: `Student@123`)* |
| `update_student` | POST | coordinator | `student_id` + student fields |
| `toggle_student` / `reset_password` / `delete_student` | POST | coordinator | `student_id` *(blocked for coordinators; reset sets `Student@123`)* |
| `promote_coordinator` / `demote_coordinator` | POST | coordinator | `student_id` *(cannot demote yourself)* |
| `set_treasurer` / `clear_treasurer` | POST | coordinator | `user_id` *(reassign/step-down restricted to current treasurer)* |
| `create_collection` / `create_event` | POST | coordinator | `title`, `description`, `amount`, `deadline`, `images[]` (1–6 required), `collection_month` / `target_amount`, `event_date` |
| `update_collection` | POST | coordinator | `collection_id` + fields + optional `images[]` |
| `delete_event_image` | POST | coordinator | `image_id` *(cannot delete the last cover image)* |
| `view_event_image` | GET | any | `id` (`image_id`) |
| `close_collection` / `reopen_collection` | POST | coordinator | `collection_id` |
| `submit_payment` | POST | student | `collection_id`, `amount`, `reference_no`, `receipt` (file) |
| `start_review` / `approve_payment` / `reject_payment` | POST | coordinator | `payment_id`, `reason` (for reject) |
| `download_receipt` | GET | any (students: own) | `id` (`receipt_id`) |
| `add_expense` / `update_expense` | POST | coordinator | `title`, `description`, `category`, `amount`, `expense_date`, `collection_id?`, `document?`, `doc_public?` |
| `approve_expense` / `reject_expense` / `delete_expense` | POST | coordinator | `expense_id` *(treasurer approval rules apply)* |
| `delete_expense_doc` | POST | coordinator | `document_id` |
| `download_expense_doc` | GET | any (students: public + approved) | `id` (`document_id`) |
| `export_csv` | GET | coordinator | `type` (`payments` / `expenses` / `collections`), `from?`, `to?`, `collection_id?` |
| `send_reminder` / `send_bulk_reminders` | POST | coordinator | `student_id?`, `collection_id?`, `mode` (`unpaid`/`overdue`/`deadline`), `days?` |
| `create_announcement` / `update_announcement` / `delete_announcement` | POST | coordinator | `announcement_id?`, `title`, `body`, `publish_date`, `publish?` |
| `publish_announcement` / `unpublish_announcement` | POST | coordinator | `announcement_id` |
| `send_notification` | POST | coordinator | `message` |
| `mark_notifications_read` / `clear_notifications` | POST | any | — |

---

## 8. Security & Limitations

- **Implemented protections:** Session ID regeneration on login, `HttpOnly` + `SameSite=Lax` cookies, 2-hour idle timeout, 5-attempt login lockout (5 min), CSRF tokens on all POSTs, PDO prepared statements, HTML output escaping (`h()`), strict role/ownership checks, validated random-name uploads served only via `actions.php` with CSP headers, CSV formula-injection neutralization, and audit logging.
- **Known academic-project limitation:** Passwords in `auth.php` and `actions.php` are currently stored and compared in **plain text**, and new/reset student accounts default to `Student@123`. Before any production deployment, migrate to `password_hash()` / `password_verify()` and generate random temporary passwords.
