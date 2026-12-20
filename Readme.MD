# EventHive

## Project Overview

EventHive is a PostgreSQL database project for an event booking platform.

It stores users, events, and bookings, and handles practical operations such as creating events, booking tickets, tracking available seats, cancelling bookings, and calculating ticket sales and revenue.

The project demonstrates relational database design using primary keys, foreign keys, constraints, and relationships, along with four core SQL concepts: joins, existence checks, filtering, and grouping.

---

## Design Considerations

- The database has three tables: `users`, `events`, and `bookings`.
- A user can have either an `attendee` or an `organizer` role.
- One organizer can create multiple events, while each event belongs to one organizer.
- One user can make multiple bookings, and one event can have multiple bookings.
- A user can book the same event more than once.
- Roles and booking statuses use CHECK constraints instead of ENUM types, making allowed values easier to modify later.
- Event availability is initialized with the total number of seats and must always stay between zero and the total seats.
- A confirmed booking reduces available seats, while cancelling a booking restores the seats.
- Organizers cannot book their own events.
- A booking stores its total price at the time of booking. Later changes to an event's ticket price do not affect existing bookings.
- Confirmed bookings are used for calculating ticket sales and revenue. Cancelled bookings are excluded.
- Passwords are stored as hashed values, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that are automatically populated.
- SQL keywords are written in UPPERCASE, and table aliases are used to keep queries readable.

---

## Database Tables

### Users Table

Stores all registered users of the EventHive platform, including attendees and organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (attendee or organizer, default attendee)
- `created_at`, `updated_at`

---

### Events Table

Stores all events created by organizers.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `title` (required)
- `description` (required)
- `category` (required, e.g. tech, music, workshop)
- `date` (required)
- `location` (required)
- `total_seats` (greater than 0)
- `available_seats` (between 0 and total_seats)
- `price` (0 or more, two decimal places)
- `organizer_id` (Foreign Key referencing Users)
- `created_at`, `updated_at`

---

### Bookings Table

Stores every ticket booking made by a user. It connects users with events.

**Attributes:**

- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing Events)
- `attendee_id` (Foreign Key referencing Users)
- `tickets_booked` (greater than 0)
- `total_price` (0 or more, fixed at booking time)
- `status` (confirmed or cancelled, default confirmed)
- `created_at`, `updated_at`

---

## Key Features

- Clean three-table relational database design with proper primary keys, foreign keys, and constraints.
- User role management with attendee and organizer roles.
- Event management with seat availability tracking.
- Ticket booking and cancellation with automatic seat adjustments.
- Booking price snapshot stored at booking time.
- Prevention of invalid bookings, including insufficient seats and booking an organizer's own event.
- Revenue calculation based only on confirmed bookings.
- Use of `INNER JOIN`, `NOT EXISTS`, `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.
- SQL queries tested in PostgreSQL against a sample dataset (5 users, 7 events, 15 bookings).

---

## Viva Video


**Video Link:https://drive.google.com/drive/folders/11Gp106CxDZdVHoHIv4DW72KgxLlkGaOc?usp=drive_link** 

---
## ERD Link
**https://lucid.app/lucidchart/9c20f205-95e1-4cf6-9046-cc2ca5d476f1/edit?invitationId=inv_94e11991-d78c-4ee3-aba5-0ea021030b8e**

---
## Conclusion

EventHive demonstrates how an event booking platform can be modelled using three related PostgreSQL tables.

It applies relational database concepts, constraints, and SQL queries to manage users, events, and bookings while maintaining data consistency.

Through joins, existence checks, filtering, and grouped reports, the project shows how SQL can be used to retrieve meaningful information about event bookings, ticket sales, and revenue.