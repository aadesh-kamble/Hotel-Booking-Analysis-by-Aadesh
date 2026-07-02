1. Created table in SQL
```SQL
CREATE TABLE actualdata_hotelbooking (
    id INT AUTO_INCREMENT PRIMARY KEY,
    hotel VARCHAR(50),
    is_canceled INT,
    lead_time INT,
    arrival_date_year INT,
    arrival_date_month VARCHAR(20),
    arrival_date_week_number INT,
    arrival_date_day_of_month INT,
    stays_in_weekend_nights INT,
    stays_in_week_nights INT,
    adults INT,
    children DECIMAL(5 , 1 ),
    babies INT,
    meal VARCHAR(20),
    country VARCHAR(10),
    market_segment VARCHAR(50),
    distribution_channel VARCHAR(50),
    is_repeated_guest INT,
    previous_cancellations INT,
    previous_bookings_not_canceled INT,
    reserved_room_type VARCHAR(10),
    assigned_room_type VARCHAR(10),
    booking_changes INT,
    deposit_type VARCHAR(50),
    agent VARCHAR(50),
    company VARCHAR(50),
    days_in_waiting_list INT,
    customer_type VARCHAR(50),
    adr DECIMAL(10 , 2 ),
    required_car_parking_spaces INT,
    total_of_special_requests INT,
    reservation_status VARCHAR(20),
    reservation_status_date DATE,
    name VARCHAR(100),
    email VARCHAR(100),
    phone_number VARCHAR(30),
    credit_card VARCHAR(30)
);
```
2. Load data into Table
``` sql
LOAD DATA INFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/hotel_booking.csv'
INTO TABLE actualdata_hotelbooking
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\r\n'
IGNORE 1 ROWS
(hotel, is_canceled, lead_time, arrival_date_year, arrival_date_month, arrival_date_week_number, arrival_date_day_of_month, stays_in_weekend_nights, stays_in_week_nights, adults, children, babies, meal, country, market_segment, distribution_channel, is_repeated_guest, previous_cancellations, previous_bookings_not_canceled, reserved_room_type, assigned_room_type, booking_changes, deposit_type, agent, company, days_in_waiting_list, customer_type, adr, required_car_parking_spaces, total_of_special_requests, reservation_status, reservation_status_date, name, email, phone_number, credit_card);
```
3. Dropped cols containing PII
```sql
alter table hotel_booking
drop column name,
drop column email,
drop column phone_number,
drop column credit_card;
```

4. Created 'Arrival Date' col
```sql
 ALTER TABLE hotel_booking ADD COLUMN arrival_date DATE;

UPDATE hotel_booking 
SET 
    arrival_date = STR_TO_DATE(CONCAT(arrival_date_year,
                    '-',
                    arrival_date_month,
                    '-',
                    arrival_date_day_of_month),
            '%Y-%M-%d');
```
5. Dropped unnecessary col
```sql
alter table hotel_booking
drop column arrival_date_year,
drop column arrival_date_month,
drop column arrival_date_day_of_month;
```

6. Added cols 
```sql
ALTER TABLE hotel_booking ADD COLUMN total_stay int;

UPDATE hotel_booking 
SET 
    total_stay = stays_in_weekend_nights + stays_in_week_nights;

ALTER TABLE hotel_booking ADD COLUMN total_guests int;

UPDATE hotel_booking 
SET 
    total_guests = adults + children + babies;

ALTER TABLE hotel_booking ADD COLUMN total_revenue decimal(10,2);

UPDATE hotel_booking 
SET 
    total_revenue = adr * total_stay;

UPDATE hotel_booking 
SET 
    stay_duration_type = CASE
        WHEN total_stay <= 6 THEN 'Short_Stay'
        WHEN total_stay <= 29 THEN 'Medium_Stay'
        ELSE 'Long_Stay'
    END;

ALTER TABLE hotel_booking ADD COLUMN season varchar(30);

UPDATE hotel_booking 
SET 
    season = CASE
        WHEN MONTH(arrival_date) IN (3 , 4, 5) THEN 'Spring'
        WHEN MONTH(arrival_date) IN (6 , 7, 8) THEN 'Summer'
        WHEN MONTH(arrival_date) IN (9 , 10, 11) THEN 'Autumn'
        WHEN MONTH(arrival_date) IN (12 , 1, 2) THEN 'Winter'
    END;

```
7. Checking for NULL Values
```sql
SELECT
SUM(id IS NULL) AS id_nulls,
SUM(hotel IS NULL) AS hotel_nulls,
SUM(is_canceled IS NULL) AS is_canceled_nulls,
SUM(lead_time IS NULL) AS lead_time_nulls,
SUM(country IS NULL) AS country_nulls,
SUM(market_segment IS NULL) AS market_segment_nulls,
SUM(deposit_type IS NULL) AS deposit_type_nulls,
SUM(customer_type IS NULL) AS customer_type_nulls,
SUM(adr IS NULL) AS adr_nulls,
SUM(agent IS NULL) AS agent_nulls,
SUM(company IS NULL) AS company_nulls
FROM hotel_bookings;
```

8. Checking for Blanks instead of NULL's
```sql
SELECT *
FROM hotel_bookings
WHERE country = ''
OR meal = ''
OR customer_type = '';
```
9. Checking for Duplicates
```sql
WITH duplicate_check AS (
    SELECT *,
           ROW_NUMBER() OVER (
               PARTITION BY
                   hotel,
                   is_canceled,
                   lead_time,
                   arrival_date,
                   adr,
                   customer_type
               ORDER BY id
           ) AS row_num
    FROM hotel_bookings
)

SELECT *
FROM duplicate_check
WHERE row_num > 1;
```

