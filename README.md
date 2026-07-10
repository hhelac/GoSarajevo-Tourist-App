# 🌍 GoSarajevo

<p align="center">
  <img width="150" height="200" alt="GoSarajevo logo" src="https://github.com/user-attachments/assets/6b64000f-238b-4632-830b-6d11b3391ce0" />
</p>

**GoSarajevo** is an advanced, intelligent web application designed as a personalized travel companion and tourist concierge for the city of Sarajevo. The platform solves the problem of fragmented tourist information by combining automated data aggregation, dynamic mapping, and a custom scheduling engine to deliver an all-in-one travel ecosystem.

---

## 📺 Application Walkthrough (Demo)
https://github.com/user-attachments/assets/5cf1aceb-c202-4da1-8286-518abd10fffd


---

## 🚀 Core Architecture & Technical Highlights

* **Automated Web Scraping Engine:** The system incorporates backend scraping modules that automatically extract, clean, and aggregate real-time data regarding cultural, sports, and entertainment events directly from external city event registries.
* **Custom Smart Planner Algorithm:** The core feature of the application is a recommendation and scheduling algorithm. Based on user-defined travel dates and a multi-tiered preference questionnaire, it dynamically computes and generates an optimized day-by-day itinerary.
* **Google Maps API Integration:** The generated itineraries are completely mapped out and visualized using the Google Maps API, drawing optimal routes, markers, and geographic paths between attractions.
* **Full CRUD Review System:** A robust user feedback loop allows registered users to create, read, update, and delete (CRUD) location reviews and star ratings with real-time state updates.
* **Automated Mailing Service (SMTP):** Integrated email marketing infrastructure allowing authorized operators to design HTML newsletter campaigns and distribute them instantly to the registered user base via a dedicated SMTP gateway.
* **Strict Role-Based Access Control (RBAC):** Complete security layer protecting API endpoints and views depending on four distinct user roles (Guest, Registered User, Operator, Administrator).

---

## 👥 User Roles & Access Control Matrix

The application enforces strict separation of concerns through an authentication and authorization layer:

* **Guest (Unauthenticated User):** * Full read access to public city directories, monuments, hidden gems, and local commercial spots (cafes, restaurants, clubs).
    * Access to real-time public transit schedules and emergency/practical city information.
* **Registered User:**
    * All Guest privileges + access to the **Smart Planner** questionnaire engine.
    * Full ownership and management of personal profile dashboards.
    * Authorized to execute full CRUD operations on location reviews.
* **Operator:**
    * Access to the dedicated Marketing and Communication Dashboard.
    * Permissions to compose, test, and distribute massive newsletter campaigns via the integrated mailing service.
* **Administrator:**
    * Full systemic control via the Central Admin Panel.
    * Managing database records, user state lifecycles, and verification of crowdsourced content.

## ✨ Comprehensive Feature Breakdown

### 🧭 The Smart Planner Engine
* **Dynamic Check-In/Check-Out Calendars:** Input precise travel periods with built-in validation preventing retroactive date selection.
* **Preference Profiling:** A granular survey tracking specific user interests (Historical Sites, Religious Heritage, Nature/Parks, Outdoor Activities, Art/Galleries, Local Gastronomy, Nightlife).
* **Hotel Accommodation Binding:** Optional lookup linking the generated route to the user's specific hotel baseline coordinates.
* **Interactive Spatial Itineraries:** Outputs structural, day-segmented schedules complete with map navigation overlays.

### 📅 Real-Time Event & Directory Cataloging
* **Scraped Event Aggregation:** Dynamic feed of live events categorized by time, venue, and popular metrics.
* **Categorized Explorable Assets:** Fast browsing through dedicated carousels for Attractions, Restaurants, Cafes, and Bars/Clubs.

### 🚌 Public Transport & Practical City Utilities
* **Comprehensive Transit Rosters:** Direct routing schedules and operational hours for city **Trams**, **Buses**, and **Trolleybuses**.
* **Emergency Contact Directory:** Direct indexing of critical municipal numbers (Police, Fire Department, Ambulance, Pediatric Clinics, General Hospitals, Mountain Rescue Service).
* **Tourist Essentials:** Comprehensive data regarding local currency, credit card acceptance standards, tax-free shopping regulations, road safety rules, coordinates, and local climate expectations.
* **Taxi & Transport Dispatches:** Instant reference for official city taxi companies including dispatch contact numbers and digital/viber communication tags.

---

## 💻 Development Team
* **Amina Đuderija**
* **Amna Hrustić**
* **Hana Helać**
* **Adna Mujić**
