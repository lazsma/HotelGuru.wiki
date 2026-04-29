# Reservation

## Data table elements

Reservation Status
* New - The reservation is created, but the Hotel didn't approve yet
* Approved - The reservation is approved by the Hotel
* Cancelled - The reservation is cancelled

Number of persons - Value shouldn't be more than the capacity of the room

Services
* Welness
* Masszázs
* Szobaszerviz
* Minibár

## API Functions

The following functions API's are needed for the Reservation handling.

* Create reservation - creates a new reservation with 'New' status
* Modify reservation status - modify the reservation status to the desired state
* Add/Remove services to the reservation
* Increase/decrease person number (Change the number of people in the reservation only)
* Get reservation details
* Get total price of reservation

# Hotel

## Mezők: 
A következő mezők szükségesek az adatbázis modellhez.
* id (Integer, Primary Key)
* name (String: 100)
* address_id (Integer, Foreign Key)
## Kapcsolatok:
A tábla kapcsolatai
* 1:1 -> Address (Címadatok)
* 1:N -> User (A hotelben dolgozó felhasználók/személyzet)
* 1:N -> Room (A hotelhez tartozó szobák)
## Metódusok:
API metódusok
get_available_rooms(hotel_id, start_date, end_date): Visszaadja a hotel adott időszakban szabad szobáinak listáját.
get_all_rooms(hotel_id): Lekérdezi a hotelhez tartozó összes szobát.
list_all_hotels(): Összes hotel listázása