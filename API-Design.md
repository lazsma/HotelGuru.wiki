# 🏨 Reservation System API Design

## 📌 Reservation

### Status
- **New** – The reservation is created, but not yet approved by the hotel  
- **Approved** – The reservation is approved  
- **Cancelled** – The reservation is cancelled  

### Constraints
- **Number of persons** must not exceed the room capacity

### Available Services
- Wellness  
- Masszázs  
- Szobaszerviz  
- Minibár  

### API Functions
- **Create reservation**  
  → Creates a new reservation with `New` status  

- **Modify reservation status**  
  → Updates the reservation status  

- **Manage services**  
  → Add / Remove services from a reservation  

- **Update person count**  
  → Increase / decrease number of people  

- **Get reservation details**  

- **calculate_price(nights)**  
  → Calculates total price based on nights and room base price  

---

## 🏨 Hotel

### Fields
- `id` *(Integer, Primary Key)*  
- `name` *(String, max 100)*  
- `address_id` *(Integer, Foreign Key)*  

### Relationships
- **1:1** → Address  
- **1:N** → Users (staff)  
- **1:N** → Rooms  

### API Methods
- **get_available_rooms(hotel_id, start_date, end_date)**  
  → Returns available rooms in given period  

- **get_all_rooms(hotel_id)**  
  → Returns all rooms of a hotel  

- **list_all_hotels()**  
  → Lists all hotels  

---

## 🛏️ Room

### Room Types (Enum)
- Egyágyas  
- Kétágyas  
- Duplaágyas  

### Fields
- `id` *(Integer, Primary Key)*  
- `is_available` *(Boolean, default: true)*  
- `status` *(String, max 50, nullable)*  
- `note` *(Text, nullable)*  
- `location` *(String, max 100, nullable)*  
- `room_number` *(String, max 10, unique)*  
- `price` *(Float)*  
- `room_type` *(String, max 50)*  
- `hotel_id` *(Integer, Foreign Key)*  

### Relationships
- **N:1** → Hotel  

### API Methods
- **update_details(price, location, room_type)**  
  → Updates basic room properties  

- **set_status(is_available, status, note)**  
  → Updates availability, status and notes  

---

## 👤 Users and Roles

### 👤 User

#### Services
- **registration(request)**  
  → Create new user  

- **login(request)**  

- **add_address(request)**  

- **list_user_roles(uid)**  
  → Returns user roles  

- **list_all_roles()**  
  → Lists all roles  

- **get_hotel(uid)**  
  → Returns associated hotel  

- **list_reservations(uid)**  
  → Lists user reservations  

- **get_reservation(re_id, uid)**  
  → Reservation details (own)  

- **get_room_extras()**  
  → Lists room extras (name, price)  

- **token_generate(user)**  
  → Authentication token generation  

#### Schemas
- `RoleSchema`  
- `AddressSchema`  
- `UserRequestSchema`  
- `UserLoginSchema`  

---

### 🛎️ Receptionist

#### Services
- **check_in(request)**  
- **check_out(request)**  
- **search_user(uid)**  
- **get_room_status(rid)**  
- **handle_reservation(re_id)**  
  → Accept / Reject reservation  

- **list_reservations()**  
- **get_reservation(re_id)**  

---

### ⚙️ Administrator

#### Services
- **change_room_extra(rid)**  
- **change_room_status(rid)**  
