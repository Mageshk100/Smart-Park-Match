# SmartParkMatch

**A parking marketplace for Chennai. Find a spot. Book it. Park with ease.**

ParkMatch is a location-based parking marketplace that connects drivers looking for convenient parking with hosts who have unused driveways, garages, and parking spaces. Drivers can discover nearby parking spots on an interactive map, book by the hour, and get directions. Hosts can list their spaces, manage booking requests, and track their earnings.

Built with Django using server-rendered pages, vanilla JavaScript, and no frontend framework.

## 🌐 Live Demo

**[https://park-match.vercel.app](https://park-match.vercel.app)**

No sign-up required. Use the **Try as a Driver** or **Try as a Host** buttons to explore the application.

The demo includes two ready-made accounts with a banner to switch between driver and host views. Try booking a parking spot as a driver, switching to the host account, and accepting the request.

## 🎬 Demo

**Driver Flow:** Explore the map, find a parking spot, make a booking, and get in-app directions.

**Host Flow:** Switch to the host dashboard, review an incoming booking request, and accept it.

Full-quality demonstration videos are available in the repository (MP4).

## 🚀 Features

### As a Driver

- **Interactive Map Search:** Discover parking spaces across Chennai and find spots near your location.
- **Advanced Filters:** Filter by price, vehicle type (car/bike), covered parking, CCTV, EV charging, guarded parking, and instant booking.
- **Flexible Sorting:** Sort available spaces by distance, price, or rating.
- **Hourly Bookings:** Select a time slot, preview the total price, and confirm your booking.
- **Instant & Manual Booking:** Some spaces are confirmed immediately, while others require host approval.
- **In-App Navigation:** Get turn-by-turn directions from your current location, predefined locations such as the airport, or any point selected on the map.
- **Digital Parking Pass:** Access your booking code, reservation times, and host contact information.
- **Booking Management:** Cancel bookings before their start time and leave reviews after completing your stay.

### As a Host

- **Easy Space Listing:** Add parking spaces by dropping a pin on the map and specifying the price, available slots, and amenities.
- **Booking Management:** Accept or decline incoming booking requests.
- **Instant Booking:** Enable automatic booking confirmations.
- **Listing Controls:** Pause or reactivate parking listings whenever needed.
- **Earnings Dashboard:** Track monthly earnings with a 14-day revenue chart.
- **Guest Management:** View currently parked vehicles and upcoming guests.
- **Performance Tracking:** Monitor customer ratings and booking activity.

## 📸 Screenshots

The repository includes screenshots covering the application's major features.

| Feature | Description |
|---|---|
| Landing Page | Interactive map displaying listed parking spaces |
| Map Search | Price markers, clustering, search radius, and filters |
| Spot Details | Pricing, availability, and customer reviews |
| Directions | Route visualization, ETA, and turn-by-turn navigation |
| Parking Pass | Booking code, reservation details, and host contact |
| Host Dashboard | Booking requests, earnings, and guest information |
| Revenue Chart | 14-day earnings visualization with a table view |
| Listing Editor | Map-based parking location selection and listing configuration |

### Mobile Experience

Responsive mobile screens cover the landing page, map search, directions, and digital parking pass.

### Live Interaction

The host dashboard updates immediately after a booking request is accepted, demonstrating the complete driver-to-host booking workflow.

## ⚙️ How It Works

### 1. Finding Nearby Parking Spaces

The search system uses a two-pass geographic filtering approach.

First, a bounding box around the search coordinates narrows down potential parking spaces at the database level. Then, the Haversine formula calculates the actual distance and filters results within the requested radius.

```python
dlat = radius / 111.0  # Approximately 111 km per degree of latitude

spots = spots.filter(
    latitude__range=(lat - dlat, lat + dlat),
    longitude__range=(lon - dlat * 1.2, lon + dlat * 1.2)
)

results = [
    s for s in spots
    if haversine(lat, lon, s.latitude, s.longitude) <= radius
]
```

This approach is sufficient for a city-scale marketplace. For larger datasets, PostgreSQL with PostGIS and spatial indexing would provide a more scalable solution.

### 2. Preventing Double Bookings

Each parking space has a defined number of available slots. A booking request can only be accepted if the number of overlapping active bookings does not exceed the available capacity.

```python
def overlapping(self, start, end):
    return self.bookings.filter(
        status__in=[PENDING, CONFIRMED],
        start__lt=end,
        end__gt=start
    )
```

The availability check happens twice:

- When a driver submits a booking request.
- Again inside a database transaction when the host accepts the request.

The second check prevents concurrent requests from occupying the same final available slot.

Drivers are also prevented from holding multiple bookings with overlapping time periods.

### 3. Authentication and Security

- Phone number and four-digit PIN-based authentication for drivers and hosts.
- PINs are securely hashed using Django's PBKDF2 password hasher.
- Legacy plain-text PINs from an earlier version are automatically re-hashed during the next successful login.
- Five incorrect PIN attempts trigger a five-minute lockout.
- Separate driver and host sessions enforced through role-based decorators.
- Booking and listing queries are scoped to their respective owners. Unauthorized ID manipulation returns a 404 response.
- CSRF protection on every form.
- Safe `?next=` redirects
