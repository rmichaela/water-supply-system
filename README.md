# AquaAlert — Water Supply Interruption Reporting and Advisory System

A Core PHP and MySQL application for Barangay Luzviminda II Extension, City of Dasmariñas, Cavite. Residents can report water interruptions, track repair status, view advisories, and request water delivery. Barangay Admins manage reports/advisories/delivery requests; Water District Staff maintain repair updates; Super Administrators manage accounts.

## Technology
- PHP 8.1+ (Core PHP; no PHP framework)
- MySQL 5.7+/MariaDB 10.4+
- PDO, HTML5, CSS3, JavaScript, Bootstrap 5, Bootstrap Icons
- XAMPP / Apache

## Installation with XAMPP
1. Copy the `water-supply-system` folder into `C:\xampp\htdocs\`.
2. Open XAMPP Control Panel and start **Apache** and **MySQL**.
3. Visit `http://localhost/phpmyadmin`.
4. Choose **Import**, select `database/database.sql`, and import it. The script creates the `water_supply_system` database and sample records. **Warning:** the SQL script drops and recreates the project tables; do not import it over data you need to keep.
5. Check `app/config/database.php`. The default XAMPP settings are host `localhost`, database `water_supply_system`, username `root`, and an empty password. Change these values if your local MySQL credentials differ.
6. Open `http://localhost/water-supply-system/public/`.

## Demo accounts
All demo accounts use password: **Password@123**

| Role | Username | Password |
|---|---|---|
| Super Administrator | `superadmin` | `Password@123` |
| Barangay Admin | `brgyadmin` | `Password@123` |
| Water District Staff | `wdstaff` | `Password@123` |
| Resident | `ana.delacruz` | `Password@123` |
| Resident | `pedro.ramos` | `Password@123` |
| Suspended Resident (login should be denied) | `lita.suspended` | `Password@123` |

Change demo credentials before any public deployment.

## User roles and modules
### Resident
- Resident self-registration and login
- Dashboard with report counts and current advisories
- Create, list, view, edit, and cancel own pending interruption reports
- View report status history and repair updates
- View advisories
- Submit and track own water delivery requests
- View notifications and update profile

### Barangay Admin
- Dashboard and report status overview
- View all reports and verify / return reports to pending
- Create, edit, and delete advisories
- Approve, decline, and schedule water delivery requests
- View report statistics

### Water District Staff
- Dashboard and repair queue
- View verified / in-repair reports
- Add repair cause, progress, and expected restoration time
- Update reports to being repaired or resolved
- View repair history

### Super Administrator
- Dashboard and account summary
- Create and edit accounts / assign roles
- Suspend, reactivate, and delete accounts

## Database tables
The five proposal tables are retained: `users`, `water_reports`, `advisories`, `repair_updates`, and `delivery_requests`. Two supporting tables are included: `report_status_history` (to show status transitions) and `notifications` (to notify residents of report changes).

## Security implemented
- PDO prepared statements for user-supplied values
- Passwords stored with `password_hash()` and checked with `password_verify()`
- Session regeneration on successful login
- Account status rechecked against the database on protected requests
- Role-based server-side authorization on protected pages
- CSRF tokens on state-changing forms
- HTML output escaping with `htmlspecialchars()`
- Residents can only access their own reports, notifications, and delivery requests
- Resident report edits/cancellations are restricted to pending reports

## Project structure
```text
app/                 configuration, controllers, models, middleware, helpers
database/            SQL setup and sample records
public/              web entry points, role pages, CSS, JavaScript, images
views/               shared layouts and authentication views
README.md             installation and usage guide
```

## Notes / limitations to verify before submission
- This is an academic/local demonstration. Configure HTTPS, secure production secrets, backups, rate limiting, and a production database account before internet deployment.
- Notifications are stored in-app; email/SMS delivery is not configured.
- Report cancellation is represented as a resolved/cancelled note because the proposal's report status list does not define a separate CANCELLED status.
- The system does not connect to a live Water District API. Repair details are entered by authorized Water District Staff.
- Test all workflows on the XAMPP version used for the examination and document any changes.

## Final verification checklist
- [ ] Import SQL successfully
- [ ] Log in with each active demo account
- [ ] Confirm suspended account is denied
- [ ] Submit, edit, and cancel a resident pending report
- [ ] Verify a report as Barangay Admin
- [ ] Add repair progress and resolve as Water District Staff
- [ ] Confirm resident can see status changes and notifications
- [ ] Create/edit/delete an advisory
- [ ] Submit and manage a delivery request
- [ ] Create/edit/suspend/reactivate/delete a user as Super Admin
- [ ] Confirm unauthorized roles receive access denied
- [ ] Capture actual application screenshots for the final exam document

## Development records
See `docs/PHASE_COMPLETION.md` for phase implementation notes, `docs/TESTING_CHECKLIST.md` for manual QA, and `docs/SCREENSHOT_GUIDE.md` for the final examination evidence checklist.

## Navigation repair build (1.1)
This package explicitly defines role navigation in both `views/layouts/header.php` and `app/helpers/functions.php` so all completed modules appear in each role's sidebar. See `docs/FIXED_NAVIGATION_UPDATE.md` for safe replacement instructions. **Do not re-import the SQL file just to apply this code update**, because the SQL setup script drops and recreates tables.
