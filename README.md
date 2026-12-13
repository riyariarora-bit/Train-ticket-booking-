# Trackline — Train Ticket Booking Demo

Trackline is a responsive, front-end train booking demo. It lets you search sample routes, compare train times and fares, select a travel class, and save a sample booking in your browser.

## Features

- Search direct sample trains by origin, destination, date, and travel class
- Swap the origin and destination
- Sort results by departure time, journey duration, or lowest fare
- View indicative fares and sample seat availability by class
- Enter passenger details and create a demo booking with a PNR
- View saved bookings, check PNR status, or cancel a demo booking
- Responsive layout for desktop and mobile

## Run locally

No build tools or dependencies are required. Clone or download the repository, then open `index.html` in a modern web browser.

```text
git clone https://github.com/riyariarora-bit/Train-ticket-booking-.git
cd Train-ticket-booking-
```

You can also serve the folder with any static web server if you prefer.

## Demo routes

The sample schedule includes direct journeys between selected city pairs, including Mumbai–New Delhi, Mumbai–Ahmedabad, Delhi–Jaipur, Mumbai–Pune, and Mumbai–Madgaon (Goa). Other station pairs show an empty state.

## Important

This project is a UI demo only. Train schedules, fares, and availability are illustrative and are not connected to a railway reservation service. Bookings are stored in the browser's `localStorage` on the current device. No real tickets are issued, and no payment details are collected.

## Built with

- HTML
- CSS
- Vanilla JavaScript
