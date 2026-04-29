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
* calculate_price(nights): Kiszámolja a szállásdíjat az éjszakák száma és a szoba alapára alapján.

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

# Room

Szobatípusok kezelése enumként
* Egyágyas
* Kétágyas
* Duplaágyas

## Mezők: 
* id (Integer, Primary Key)
* is_available (Boolean, default: True) - Kiadható-e?
* status (String: 50, nullable) - Állapot
* note (Text, nullable) - Megjegyzés
* location (String: 100, nullable) - Helye (pl. 1. emelet)
* room_number (String: 10, unique) - Szobaszám
* price (Float) - Ár
* room_type (String: 50) - Típus
* hotel_id (Integer, Foreign Key)

## Kapcsolatok:

* N:1 -> Hotel (Melyik hotelhez tartozik a szoba)

## Metódusok:
* update_details(price, location, room_type): A szoba alapvető adatainak frissítése.
* set_status(is_available, status, note): A szoba elérhetőségének és állapotának módosítása (pl. kiadható-e, mi a státusza és a megjegyzés).

# Users and Roles

## User
	### service:
 		registration(request) - Új user hozzáadás DB-hez
 		login(request)
 		add_address(request)
 		list_user_roles(uid) - milyen szerepe/engedélye van a usernek
		list_all_roles - összes szerep/engedély kilistázása
 		get_hotel(uid) - hotel mező visszaadása(hol dolgozik)
 		list_reservations(uid) - foglalások kilistázása(saját)
 		get_reservation(re_id,uid) - egy foglalás részletezése(saját)
 		get_room_extras : összes extra listázása adott szobához(név,ár)
 		token_generate(user : User)//authentikálás, login időtartam
					
	### schemas:
 		RoleSchema
 		AddressSchema
 		UserRequestSchema
 		UserLoginSchema

## Receptionist:
	### service:
		check_in(request)
		check_out(request)
		search_user(uid)
		get_room_status(rid)
		foglalás_elfogadása/visszautasítása(re_id)
		list_reservations - foglalások kilistázása
		get_reservation(re_id) - egy foglalás részletezése
			
## Administrator:
	### service:
		change_room_extra(rid)
		change_room_status(rid)