# 📄 Pharmacy Database System — DBMS Project  
**Course:** Database Management Systems (DBMS)  
**Group Members:**  
- Furqan Ahmed — 01-134211-022  
- Muhammad Talal Ashraf — 01-134211-070  
- Fazal Haq — 01-134202-024  
**Year:** 2022  

## 📘 Overview  
This folder contains all the materials for our DBMS project **“Pharmacy Database System.”**  
The aim of the project is to design a complete database solution for a pharmacy, covering customers, prescriptions, orders, billing, medicine inventory, and notifications.

This folder includes:  
- **Detailed Project Report (PDF)**  
- **Presentation (Slides)**  
- **SQL Script for table creation**  
- **Stored procedures (implemented in SQL)**  

---

## 📂 What the Detailed Report Contains

### **1. Introduction**  
Explains:  
- How pharmacies operate differently from normal shops  
- Legal restrictions on prescription drugs  
- Need for background checks, controlled quantities, and expiry handling  
- Importance of automated billing, inventory tracking, and safe disposal of expired medicine  

### **2. Requirements / Domain Entities**  
The report describes the following main entities and their roles:

- **Customer** – medical history, personal data, purchase restrictions  
- **Insurance** – insurance policy details linked to customers  
- **Employee** – pharmacists, license requirements  
- **Prescription** – drug limits, validation rules  
- **Order** – medicines requested by the customer  
- **Bill** – final payment calculation  
- **Medicine (Inventory)** – stock levels, expiry, disposal rules  
- **Notifications** – alerts for expiring drugs, inventory warnings  

### **3. ER Modelling**  
The report includes:  
- Complete **ER description**  
- **ER Diagram** showing all relationships between entities  

### **4. Architecture**  
Describes the overall workflow of the system, including:  
- Prescription validation  
- Order creation  
- Billing flow  
- Inventory updates  
- Notification triggers for expiry and low stock  

### **5. Relations & Normalization**  
Includes:  
- Converted relational schema for all entities  
- Step-by-step **normalization up to 3NF**  
- Justification for each normalization decision  

### **6. Table Creation (SQL)**  
The PDF lists:  
- SQL `CREATE TABLE` statements for all entities  
- Primary and foreign key constraints  
- Attribute definitions  
- Relationship mappings  

### **7. Stored Procedures (SQL)**  
The report documents and explains the following procedures:

- **Generate Bill** – calculates total cost and applies prescription/insurance rules  
- **Add Drug to Order** – validates stock, prescription limits  
- **Report Expiring Drugs** – finds medicines nearing expiry  
- **Dispose Expired Drugs** – removes expired drugs from inventory  
- **Send Notifications** – alerts customers or admin about critical events  

---

## 📂 Additional Files Included in This Folder

### **▶ Presentation (PPT)**  
Contains slides summarizing:  
- Problem statement  
- ERD  
- Architecture  
- Normalization  
- Tables  
- Procedures  
- Final workflow  

### **▶ SQL Script**  
Includes:  
- Full database schema  
- Table creation statements  
- Stored procedures  
- Test data (if included)

---

## 📦 Summary  
This project demonstrates a complete DBMS solution for a real-world scenario: managing a pharmacy's operations from prescription handling to billing and expiry management.  
The report, SQL script, and procedures together show a full understanding of **database design, ER modelling, normalization, and implementation.**

---

