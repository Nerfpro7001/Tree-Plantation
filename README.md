<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Plantation Drive</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>A tree today, a better world tomorrow.</h1>
        <p>Join us on <strong>5th June 2026</strong> for World Environment Day</p>
    </header>

    <section id="poster">
        <img src="poster.jpg" alt="Plantation Drive Poster">
    </section>

    <section id="event-details">
        <h2>Event Details</h2>
        <div id="details-container">
            <p>Date: 5th June 2026</p>
            <p>Time: 9:00 AM - 4:00 PM</p>
            <p>Location: City Park, Hafizabad</p>
            <p>Description: Join us in planting trees and making our city greener. Volunteers of all ages welcome!</p>
        </div>
        <button onclick="editDetails()">Edit Details</button>
    </section>

    <section id="volunteer">
        <h2>Volunteer Registration</h2>
        <form id="volunteer-form" onsubmit="registerVolunteer(event)">
            <input type="text" placeholder="Full Name" required name="name">
            <input type="email" placeholder="Email" required name="email">
            <input type="text" placeholder="Phone Number" required name="phone">
            <button type="submit">Register</button>
        </form>
        <p id="registration-message"></p>
    </section>

    <section id="tree-counter">
        <h2>Tree Counter / Impact Tracker</h2>
        <p>Trees Planted: <span id="tree-count">0</span></p>
        <button onclick="plantTree()">Plant a Tree</button>
    </section>

    <footer>
        <p>&copy; 2026 Plantation Drive | World Environment Day</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
