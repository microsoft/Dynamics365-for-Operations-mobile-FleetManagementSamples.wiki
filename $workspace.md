$workspace is the page name of the workspace page for each app.

We can now access the workspace page by using $workspace as page name.

### example

// Pages:
	const pageNames = {
		AllReservations: "All-Reservations",
		ReservationDetails: "Reservation-details",
		AllCustomers: "All-Customers",
		CustomerDetails: "Customer-details",
		CustomerRentals: "Customer-rentals",
		AllVehicles: "All-Vehicles",
		ActiveReservations:  "All-Active-Reservations",
		ReservationDiscounts: "Reservation-discounts",
		DiscountDetails: "Discount-details",
		ReservationCharges:"Rental-charges",
		WorkSpace: "$workspace"
	};

metadataService.addLink(pageNames.WorkSpace, pageNames.CustomerRentals, controlNames.CustomerRentals, 'Rentals', false);