<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Motorway Smart City Khanewal</title>

<style>
    body {
        margin: 0;
        font-family: 'Arial';
        background: #000;
        color: #eee;
    }

    /* Background video */
    #bgVideo {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        object-fit: cover;
        z-index: -1;
        filter: brightness(40%);
    }

    /* Golden Logo */
    .logo {
        width: 90px;
        margin: 0 auto 10px;
        display: block;
        filter: drop-shadow(0 0 10px gold);
    }

    header {
        text-align: center;
        padding: 60px 20px;
        color: gold;
        font-size: 32px;
        font-weight: bold;
        text-shadow: 0 0 12px #000;
    }

    header small {
        color: #ffdd55;
        font-size: 18px;
    }

    nav {
        background: rgba(0,0,0,0.7);
        padding: 12px;
        display: flex;
        justify-content: center;
        gap: 15px;
        border-bottom: 2px solid gold;
    }

    nav a {
        color: gold;
        text-decoration: none;
        padding: 10px 18px;
        border: 1px solid gold;
        border-radius: 5px;
        transition: 0.3s;
    }

    nav a:hover {
        background: gold;
        color: #000;
    }

    .section {
        background: rgba(0,0,0,0.7);
        margin: 15px;
        padding: 20px;
        border-left: 4px solid gold;
        border-radius: 8px;
    }

    h2 {
        color: gold;
    }

    .card {
        background: rgba(0,0,0,0.6);
        border: 1px solid gold;
        padding: 15px;
        margin-top: 10px;
        border-radius: 5px;
    }

    footer {
        background: rgba(0,0,0,0.7);
        text-align: center;
        padding: 20px;
        color: gold;
        margin-top: 20px;
        border-top: 2px solid gold;
    }

    /* WhatsApp Floating Button */
    .whatsapp-btn {
        position: fixed;
        bottom: 20px;
        right: 20px;
        background-color: #25D366;
        color: white;
        font-size: 18px;
        padding: 14px 16px;
        border-radius: 50%;
        text-align: center;
        box-shadow: 0px 0px 10px #000;
        z-index: 9999;
        text-decoration: none;
    }

    .whatsapp-btn:hover {
        background-color: #1ebe5d;
    }
</style>
</head>

<body>

<!-- Background Video -->
<video autoplay muted loop id="bgVideo">
    <source src="https://cdn.pixabay.com/vimeo/421554352/luxury-41920.mp4?width=640" type="video/mp4">
</video>

<!-- Golden Logo -->
<img src="https://i.ibb.co/8mnPJ3t/golden-logo.png" class="logo">

<header>
    Motorway Smart City Khanewal  
    <br>
    <small>Contact: 03064473000</small>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Projects</a>
    <a href="#">Contact</a>
</nav>

<div class="section">
    <h2>Welcome</h2>
    <p>Experience luxury living at Motorway Smart City Khanewal — premium lifestyle, prime location, and world-class development.</p>
</div>

<div class="section">
    <h2>About Us</h2>
    <p>We provide elite residential and commercial plots with modern luxury features, security, and investment potential.</p>
</div>

<div class="section">
    <h2>Our Projects</h2>
    <div class="card">🏡 Premium Residential Plots</div>
    <div class="card">🏙 Luxury Commercial Zone</div>
    <div class="card">🌆 Smart City Modern Facilities</div>
    <div class="card">🎥 24/7 Security Surveillance</div>
</div>

<div class="section">
    <h2>Contact Us</h2>
    <p><b>Phone:</b> 03064473000</p>
    <p><b>Email:</b> info@motorwaysmartcity.com</p>
</div>

<footer>
    © 2025 Motorway Smart City Khanewal — Luxury Living.
</footer>

<!-- WhatsApp Floating Button -->
<a class="whatsapp-btn" href="https://wa.me/923064473000" target="_blank">💬</a>

</body>
</html>
