# PUP Santa Rosa LetterDMS — Team Setup & Architecture Guide

**PUP Santa Rosa LetterDMS** is a web-based formal document generator and management system built for students of the **Polytechnic University of the Philippines – Santa Rosa Campus (PUP-SRC)**.

It eliminates manual handwriting and formatting errors on Campus Registrar (ARO) request forms by allowing students to select official templates, automatically populate their details, preview documents in A4 format, and export print-ready PDFs.

---

## 1. Teammate Local Setup Instructions

Because the project uses a **shared Azure Database for MySQL (Flexible Server)** in the cloud, everyone on the team connects to the same live database, templates, and test accounts automatically.

### Step 1: Clone & Install Dependencies

```bash
git clone https://github.com/AqUwUaain/pup-letter-dms.git
cd pup-letter-dms

composer install
npm install && npm run build
```

### Step 2: Configure `.env`

Copy `.env.example` to `.env` using:

```bash
cp .env.example .env
```

Generate an application key and link the storage directory:

```bash
php artisan key:generate
php artisan storage:link
```

Replace the `APP_NAME` and `DB_*` lines in your `.env` file with these exact values.

**Note:** Ask Seprhey in the group chat for the `DB_PASSWORD` if it has not been shared.

```ini
APP_NAME="PUP Santa Rosa LetterDMS"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=pup-letterdms-mysql.mysql.database.azure.com
DB_PORT=3306
DB_DATABASE=pup_letter_dms
DB_USERNAME=pupadmin
DB_PASSWORD=YOUR_AZURE_DB_PASSWORD
```

### Step 3: Run the Development Server

Clear the configuration cache:

```bash
php artisan config:clear
```

Start the Laravel development server:

```bash
php artisan serve
```

Open the following URL in your browser:

**http://127.0.0.1:8000**

> **CRITICAL RULE FOR THE TEAM**
>
> **DO NOT run `php artisan migrate:fresh`!**
>
> The shared Azure MySQL database already contains all 3NF tables, indexes, and 27 seeded PUP-SRC Registrar templates.
>
> Running `migrate:fresh` will wipe the database for everyone.
>
> Only run `php artisan migrate` when a new migration file has been created and needs to be applied.

---

## 2. Default Login Credentials (Seeded in Azure DB)

| Role | Email | Password | Access Level |
|---|---|---|---|
| **Student** | `student@pupsrc.edu.ph` | `Student@1234` | Browse templates, generate letters, download PDFs, print documents, and view Status & History. |
| **Admin / ARO Staff** | `admin@pupsrc.edu.ph` | `Admin@1234` | Full access, including the Manage panel for creating, editing, enabling/disabling templates, and reviewing requests. |

**Note:** Any new user who registers through the website is automatically assigned the `student` role.

---

## 3. How the Website Works (Current MVP Flow)

### 3.1 Indexed Template Catalog (`/` Home)

- Queries `letter_templates` normalized under the following categories:
  - ARO / Registrar Document Request
  - Certifications & Verification
  - Graduation & Permanent Records
  - Academic & Student Letters
- Features live **AJAX/Fetch Indexed Search** through `/api/templates/search`.
- Uses MySQL `FULLTEXT` and composite indexes to allow students to instantly filter all 27 official PUP-SRC Registrar services, including:
  - COG
  - COR
  - CTC
  - Informative Copy of Grades
  - TOR
  - Diploma
  - COE
  - Honorable Dismissal

### 3.2 Dynamic Letter Builder & Live A4 Preview (`/letters/create/{template}`)

- Automatically fills in student details from the authenticated user's profile:
  - Name
  - Student Number
  - Course/Section
- For the **Master ARO Form (`PUP-ARO-MASTER`)**, students can:
  - Select multiple Registrar documents at once.
  - Specify School Year and Semester.
  - Indicate the Number of Copies per document.
  - View a live replica of the official PUP Santa Rosa Registrar form.
- The form is addressed to **Engr. Emy Lou G. Alinsod**.

### 3.3 Instant Print & PDF Export (`/letters/{id}` & `/letters/{id}/pdf`)

- Once generated, the letter is saved to the student's **History** (`letter_requests`).
- Each request receives a unique reference number using this format:

  `REQ-2026-XXXXXX`

- Students can:
  - Download the official PDF, rendered through `barryvdh/laravel-dompdf` in A4 format.
  - Print documents directly using `window.print()`.
- The `@media print` CSS hides the website navigation bar and buttons to ensure clean document printing.

---

## 4. Real-World PUP Santa Rosa Registrar Workflow & Future Roadmap

### Why Students Cannot Just "Submit Online" Immediately

In the actual **PUP Santa Rosa Campus** process, generating the request letter is only the first step of a physical, multi-office workflow.

### Current Physical Registrar Process

1. **Generate & Print Request Letter (This App)**

   The student fills out the ARO Request Letter online, downloads or prints the PDF, and signs it.

2. **Pay at the Cashier's Office**

   The student brings the printed request letter to the campus Cashier to pay the corresponding document fee and receives an **Official Receipt (OR)**.

3. **Submit to the Registrar / ARO Window**

   The student presents the printed request letter and Cashier Official Receipt to the ARO staff.

   The staff records the `Receipt No.` and `Date Paid` in the bottom-right section of the form and assigns a claiming date or stub.

4. **Claim Document**

   The student returns on the scheduled release date to claim the processed credential.

### Future Features the Team Can Build Next (Phase 2)

To bridge the physical Cashier-to-Registrar gap without breaking the actual campus process, the system can be expanded with the following features:

#### 1. Receipt Verification Upload (`Status` Flow)

- Allow students to upload a photo or scanned copy of their **Official Receipt (OR)** after paying at the Cashier.
- Allow students to enter their OR Number and Date Paid.
- Update the request status through the following workflow:

  `pending_payment` → `receipt_submitted`

#### 2. ARO Staff Claim Scheduling (`Manage` Panel)

Once ARO staff verify the uploaded receipt, they can:

- Input the Official Receipt Number.
- Record the Date Paid.
- Set the Scheduled Claim Date and Time.
- Update the student's request status:

  `processing` → `ready_for_claim`

#### 3. Profile Auto-Fill Completion

Add the following fields directly to the `/profile` page:

- `student_number`
- `program_section`
- `contact_number`

This will allow newly registered students to save their information and avoid repeatedly entering their student number and course details on every form.

#### 4. Template Editor in `Manage`

Expand the Manage panel by adding an **Edit** form alongside the existing features:

- Create templates.
- Edit templates.
- Enable/Disable templates.
- Delete templates.

This will provide full template CRUD functionality.

---

## 5. Git Collaboration Workflow for Groupmates

Always pull the latest changes before editing code to minimize merge conflicts.

### Step 1: Pull the Latest Changes

```bash
git pull origin main
```

### Step 2: Make Your Changes

Edit the project files as needed.

### Step 3: Stage Your Changes

```bash
git add .
```

### Step 4: Commit Your Changes

```bash
git commit -m "Describe what you added or fixed"
```

### Step 5: Push to GitHub

```bash
git push origin main
```


**PUP Santa Rosa LetterDMS**  
*Polytechnic University of the Philippines – Santa Rosa Campus*