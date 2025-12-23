# Vehicle Rental Management System

A robust PostgreSQL database schema designed to manage a fleet of rental vehicles, track registered users, and handle the lifecycle of bookings.

## 🚀 Project Overview
This project provides a backend data structure for a rental platform. It ensures data integrity through relational constraints (Foreign Keys), data validation (CHECK constraints), and optimized querying for business insights.

## 📊 Database Schema
The system consists of three core tables:
- **Vehicles**: Stores vehicle specifications, pricing, and current maintenance status.
- **Users**: Manages customer profiles and driver's license verification.
- **Bookings**: Tracks the relationship between users and vehicles, including dates and status.



## 🔍 Query Explanations
The project includes several analytical queries to solve common business problems:

### Query 1

``` sql
select b.booking_id,u.name as customer_name,v.name as vehicle_name ,b.start_date,b.end_date,b.status from bookings b join users u on u.user_id = b.user_id join vehicles v on v.vehicle_id = b.vehicle_id
```

### Query 2 

``` sql
select v.* from vehicles v left join bookings b on v.vehicle_id = b.vehicle_id where b.booking_id is null
```

### Query 3

``` sql
select * from vehicles where type = 'car' and availability_status='available'
```

### Query 4

```sql
select v.name ,count(*) as total_bookings from bookings b join vehicles v on b.vehicle_id=v.vehicle_id
group by v.name having count(*) > 2
```
