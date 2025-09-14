# 🏥 HealthDB – Healthcare Management SQL Project

## 📌 Project Overview

This project is a **healthcare management database** designed to simulate the operations of a hospital or clinic.
It contains **7 interrelated tables** that store information about patients, doctors, appointments, prescriptions, and billing.

The goal of this project is to:

* Analyze healthcare operations through structured SQL queries.
* Explore patient and doctor data, billing records, and prescriptions.
* Gain insights into appointments, treatment trends, and payment statuses.
* Provide a practical database schema for learning SQL in the context of healthcare systems.

---

## 📂 Database Schema (Tables)

The uploaded SQL file contains **7 tables**:

1. **patients** – Stores patient details (ID, name, gender, DOB, contact info).
2. **doctors** – Contains doctor details (ID, name, specialty, etc.).
3. **appointments** – Records appointments between patients and doctors (date, reason, status).
4. **prescriptions** – Stores prescribed medicines, dosage, and instructions linked to appointments.
5. **billing** – Manages billing data (amount, payment date, status: Paid/Pending).
6. **(supporting relationships)** – Tables connect patients, doctors, and appointments.
7. **(extended data)** – Additional relationships such as billing with prescriptions for pending payments.

---

## ⚙️ Features Demonstrated

* **Patient Management**:

  * Retrieve patient details and recent appointments.
  * Track patients with no appointments or unpaid bills.

* **Doctor & Appointment Insights**:

  * Doctor-wise and specialty-wise appointment counts.
  * Latest and upcoming appointments per patient.
  * Doctors’ total billed revenue.

* **Billing & Payments**:

  * Identify paid vs pending billing records.
  * Monthly billing trends by payment status.
  * Patient-wise and doctor-wise billing totals.

* **Prescription Analysis**:

  * Retrieve prescriptions linked to specific appointments.
  * Analyze most frequently prescribed medications.
  * Pending billing cases with active prescriptions.

* **Operational Metrics**:

  * Attrition of appointments with no billing records.
  * Most common appointment reasons.
  * Appointment frequency by date.

---

## 🚀 How to Use

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/healthdb.git
   cd healthdb
   ```

2. Import the provided **SQL file** into your database (MySQL, PostgreSQL, or SQLite).

3. Use the database **`healthdb`** and explore the tables (`patients`, `doctors`, `appointments`, `billing`, `prescriptions`, etc.).

4. Run SQL queries to analyze healthcare operations and extract insights.

---

## 🎯 Example Use Cases

* Track **total billed vs paid amounts** across all patients.
* Find **doctors with the most appointments or highest revenue**.
* Identify **patients with unpaid bills** or high appointment frequency.
* List **most common reasons for appointments**.
* Analyze **monthly billing and appointment trends**.

---

## 🛠️ Tools & Technologies

* **SQL (MySQL/PostgreSQL/SQLite compatible)**
* **Relational Database Design**
* **GitHub** for version control

---

## 📌 Future Enhancements

* Add support for **hospital staff, departments, and room allocations**.
* Build **dashboards** for visualizing patient visits, doctor performance, and financials.
* Implement **stored procedures and triggers** for automated billing updates.
* Extend schema with **insurance claims and lab test records**.

---

## 👨‍💻 Author

Developed by **[Piyush Thool]** ✨
This project is for **educational purposes**, focusing on SQL practice with healthcare data.

