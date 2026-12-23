# Tourism bookings and transport records in MySQL

Muhammad Usman Shah · Database Engineering final project

I designed a database with 15 tables to connect bookings and payments with destinations, transport routes and vehicle records. One question I wanted to answer was which destinations had no bookings. An inner join would leave those places out of the results.

[Entity relationships](erd.png) · [Extended diagram](eerd.png) · [Report](Tourism_Management_System_Report.pdf) · [Original results](Tourism_Management_System_Results.pdf)

## Run the scripts in MySQL Workbench

Use a fresh MySQL instance or check that the name `TourismManagementSystem` is available. The scripts select that database by name.

1. [Create the tables](01_create_tables.sql). This defines the tables and their relationships.
2. [Check the schema](02_verification_queries.sql). Review the table definitions and row counts.
3. [Run the seven queries](03_analysis_queries.sql) after loading your own records.

**Why the tables start empty.** The SQL files contain the schema and queries. The rows used for the original charts are not included. The screenshots below show the results from the course submission.

## Reading the queries

- **Query 2** starts from destinations and uses two left joins. Counting `b.booking_id` gives zero for a destination with no matching booking.
- **Query 5** adds only completed payments, grouped by payment method.
- **Query 6** groups recorded vehicle alerts by severity. The SQL works with stored readings. It does not connect to a live sensor.

## SQL output
| No. | Output | View |
|---|---|---|
| 1 | Tourist Nationality Distribution | [View Result](nationality_distribution.png) |
| 2 | Most Booked Destinations – Part 1 | [View Result](most_booked_destinations_1.png) |
| 3 | Most Booked Destinations – Part 2 | [View Result](most_booked_destinations_2.png) |
| 4 | Scheduled Transport Routes | [View Result](scheduled_routes.png) |
| 5 | Booking Status Summary | [View Result](booking_status%20%281%29.png) |
| 6 | Revenue by Payment Method | [View Result](revenue_by_payment_method.png) |
| 7 | IoT Alerts by Severity | [View Result](alerts_by_severity.png) |
| 8 | Database Record Counts | [View Result](record_counts.png) |
| 9 | Booking Table Structure | [View Result](bookings_structure.png) |

---

## Power BI Visualizations


| Dashboard | Description | View |
|---|---|---|
| Booking Status | Distribution of booking records by status | [View Chart](booking_status.png) |
| Payment Status | Payment status distribution | [View Chart](payment_status.png) |
| Tourist Nationality and Gender | Tourist information by nationality and gender | [View Chart](tourist_nationality_and_gender.png) |
