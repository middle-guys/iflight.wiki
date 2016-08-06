![Diagram](http://i.imgur.com/7PRZAJd.png)

### user
* is_admin: admin or normal user
* is_registered: in case a guest (not have an account) buy ticket, we will create a new account with this value is `false`. The purpose is using for future.

### plane_category
* category: type of plane. 1: vietjet, 2: jetstar, 3: vietnam airline
* name: e.g: Vietjet Air, Jetstar, Vietnam Airline
* short_name: e.g: Vietjet, Jetstar, VNAirline

### airport
* is_domestic: the airport is domestic or not

### route
Itinerary that airlines support
* is_domestic: route is domestic only when original airport and destination airport are domestic

### order
When user books successfully, system will create an order
* status: status of order. 1: order is reserving successfully with CODE booking, 2: order already done, export ticket successfully, 3: order is booked failed (error occurs when booking), 4: order is canceled
* adult, child, infant: number of adult, child and infant in that flight
* time_expired: when order is reserving (status = 1), it has a time when the reserving is expired on airline system
* price_total: total price that customer has to pay

### flight
* category: 1. flight is for depart way, 2. flight is for return way
* time_depart: time depart
* time_arrive: time arrive
* code_flight: code of flight (e.g: VJ231)
* code_book: booking code
* price_web: the original price from airline website (not include any taxes or extra charge)
* price_total: total price of this flight, including: taxes, extra charge and for all passenger(s) in flight

### passenger
* no: numerical order of passenger (start from 1)
* dob: date of birth (required for child and infant)
* category: 1: adult, 2: child, 3: infant
* depart_lug_weight: weight of luggage claim in depart type flight
* return_lug_weight: weight of luggage claim in return type flight