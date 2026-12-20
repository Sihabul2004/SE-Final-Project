# Database Design

## 1. Overview

The database is designed to store and manage hotel information, including guests, rooms, reservations, and payments.

## 2. Main Entities

### Guest
- guest_id (Primary Key)
- name
- email
- phone
- address

### Room
- room_id (Primary Key)
- room_number
- room_type
- price
- status

### Reservation
- reservation_id (Primary Key)
- guest_id (Foreign Key)
- room_id (Foreign Key)
- check_in_date
- check_out_date
- reservation_status

### Payment
- payment_id (Primary Key)
- reservation_id (Foreign Key)
- amount
- payment_date
- payment_method

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    GUEST ||--o{ RESERVATION : makes
    ROOM ||--o{ RESERVATION : assigned_to
    RESERVATION ||--o{ PAYMENT : has

    GUEST {
        int guest_id PK
        string name
        string email
        string phone
        string address
    }

    ROOM {
        int room_id PK
        string room_number
        string room_type
        float price
        string status
    }

    RESERVATION {
        int reservation_id PK
        int guest_id FK
        int room_id FK
        date check_in_date
        date check_out_date
        string reservation_status
    }

    PAYMENT {
        int payment_id PK
        int reservation_id FK
        float amount
        date payment_date
        string payment_method
    }
```

## 4. Relationships

- One guest can make multiple reservations.
- One room can be associated with multiple reservations over time.
- One reservation can have multiple payments.

## 5. Expected Outcome

The database will organize hotel information and maintain relationships between guests, rooms, reservations, and payments.