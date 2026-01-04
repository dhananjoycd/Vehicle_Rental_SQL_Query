# Vehicle Rental System (SQL)

This document presents **SQL problems**, their **solutions**, and the **techniques used**, based on a simple **Vehicle Rental System** database.

---

## 1. Problem: Create a Users Table

### Objective

Store user information such as name, email, phone number, and role.

### Solution

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    phone VARCHAR(20),
    role VARCHAR(50) DEFAULT 'Customer'
);
```

### Technique Used

- SERIAL for auto-increment
- PRIMARY KEY
- UNIQUE constraint
- DEFAULT value

---

## 2. Problem: Insert Sample Users

### Solution

```sql
INSERT INTO users (user_id, name, email, phone, role)
VALUES
    (1, 'Alice', 'alice@example.com', '1234567890', 'Customer'),
    (2, 'Bob', 'bob@example.com', '0987654321', 'Admin'),
    (3, 'Charlie', 'charlie@example.com', '1122334455', 'Customer');
```

### Technique Used

- Multiple row insertion

---

## 3. Problem: Create Vehicles Table

### Solution

```sql
CREATE TABLE vehicles (
    vehicle_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(20) NOT NULL,
    model INTEGER NOT NULL,
    registration_number VARCHAR(50) UNIQUE NOT NULL,
    rental_price DECIMAL(10, 2) NOT NULL,
    status VARCHAR(20)
);
```

### Technique Used

- Entity table design
- DECIMAL for price
- UNIQUE constraint

---

## 4. Problem: Insert Vehicles

### Solution

```sql
INSERT INTO vehicles (vehicle_id, name, type, model, registration_number, rental_price, status)
VALUES
    (1, 'Toyota Corolla', 'car', 2022, 'ABC-123', 50.00, 'available'),
    (2, 'Honda Civic', 'car', 2021, 'DEF-456', 60.00, 'rented'),
    (3, 'Yamaha R15', 'bike', 2023, 'GHI-789', 30.00, 'available'),
    (4, 'Ford F-150', 'truck', 2020, 'JKL-012', 100.00, 'maintenance');
```

---

## 5. Problem: Create Bookings Table

### Solution

```sql
CREATE TABLE bookings (
    booking_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id),
    vehicle_id INTEGER REFERENCES vehicles(vehicle_id),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    status VARCHAR(20),
    total_cost DECIMAL(10, 2)
);
```

### Technique Used

- Foreign Keys
- Referential Integrity

---

## 6. Problem: Insert Bookings

### Solution

```sql
INSERT INTO bookings (booking_id, user_id, vehicle_id, start_date, end_date, status, total_cost)
VALUES
    (1, 1, 2, '2023-10-01', '2023-10-05', 'completed', 240.00),
    (2, 1, 2, '2023-11-01', '2023-11-03', 'completed', 120.00),
    (3, 3, 2, '2023-12-01', '2023-12-02', 'confirmed', 60.00),
    (4, 1, 1, '2023-12-10', '2023-12-12', 'pending', 100.00);
```

---

## 7. Problem: Show All Bookings with Details

### Solution

```sql
SELECT
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM bookings b
JOIN users u ON b.user_id = u.user_id
JOIN vehicles v ON b.vehicle_id = v.vehicle_id
ORDER BY b.booking_id;
```

### Technique Used

- JOIN
- Aliasing
- ORDER BY

---

## 8. Problem: Vehicles Never Booked

### Solution

```sql
SELECT * FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1 FROM bookings b WHERE b.vehicle_id = v.vehicle_id
);
```

### Technique Used

- Subquery
- NOT EXISTS

---

## 9. Problem: Available Cars

### Solution

```sql
SELECT * FROM vehicles
WHERE type = 'car' AND status = 'available';
```

---

## 10. Problem: Vehicles Booked More Than Twice

### SolutionP

```sql
SELECT
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM bookings b
JOIN vehicles v ON b.vehicle_id = v.vehicle_id
GROUP BY v.name
HAVING COUNT(b.booking_id) > 2;
```

### Technique Used

- COUNT
- GROUP BY
- HAVING

---

## ER Diagram (ERD)

Visual representation of the **Vehicle Rental System database structure**:

Click the Here, [ERD Preview](https://drawsql.app/teams/dhananjoy-chandra/diagrams/rental-vehicle) to view the full ER Diagram on drawSQL.
