
```sql
CREATE DATABASE `blood_donation`;

USE `blood_donation`;

CREATE TABLE `donors` (
    `id` INT AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255),
    `age` INT,
    `blood_type` VARCHAR(10),
    `contact` VARCHAR(10)
);
```
```bash
streamlit run app.py
```