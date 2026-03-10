<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ANITA LOGISTICS & SERVICES</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
<style>
body{margin:0;font-family:Poppins, sans-serif;background:#0b1c2c;color:white}
header{display:flex;justify-content:space-between;align-items:center;padding:20px 40px;background:#061421}
header h1{color:#00e5ff}
nav a{margin:0 15px;color:white;text-decoration:none;font-weight:500}
nav a:hover{color:#00e5ff}
.login-btn{background:#00e5ff;color:#000;padding:8px 18px;border-radius:20px}
.hero{height:80vh;background:linear-gradient(120deg,#02111f,#0b2e4f);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center}
.hero h2{font-size:48px;color:#00e5ff}
.hero p{max-width:700px}
.track-box{margin-top:20px}
.track-box input{padding:12px;width:250px;border:none;border-radius:4px}
.track-box button{padding:12px 20px;background:#00e5ff;border:none;margin-left:10px}
section{padding:60px 10%}
.section-title{font-size:32px;color:#00e5ff;margin-bottom:20px}
.services{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
.card{background:#112c45;padding:20px;border-radius:10px;transition:0.3s}
.card:hover{transform:translateY(-8px);box-shadow:0 10px 30px rgba(0,0,0,0.4)}
.gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:15px}
.gallery img{width:100%;border-radius:8px}
.reviews{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:20px}
.review{background:#112c45;padding:20px;border-radius:10px}
.contact{display:grid;grid-template-columns:1fr 1fr;gap:40px}
footer{text-align:center;padding:20px;background:#061421}
@media(max-width:768px){.contact{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<h1>ANITA LOGISTICS</h1>
<nav>
<a href="#">Home</a>
<a href="#about">About</a>
<a href="#services">Services</a>
<a href="#tracking">Tracking</a>
<a href="#gallery">Gallery</a>
<a href="#contact">Contact</a>
<a class="login-btn" href="#">Login</a>
</nav>
</header>

<section class="hero">
<h2>Fast & Reliable Courier Solutions</h2>
<p>ANITA LOGISTICS & SERVICES provides secure parcel delivery, shipment tracking and logistics solutions across India.</p>
<div class="track-box">
<input placeholder="Enter Tracking ID">
<button>TRACK</button>
</div>
</section>

<section id="about">
<h2 class="section-title">About Us</h2>
<p>ANITA LOGISTICS & SERVICES is a professional courier service center located in Pipli, Kurukshetra, Haryana. We help individuals and businesses send parcels safely and quickly with reliable logistics support.</p>
</section>

<section id="services">
<h2 class="section-title">Services</h2>
<div class="services">
<div class="card"><h3>Create Shipment</h3><p>Create and manage shipments easily.</p></div>
<div class="card"><h3>Shipping Rates</h3><p>Check delivery time and shipping costs.</p></div>
<div class="card"><h3>Pickup Service</h3><p>Schedule and manage parcel pickups.</p></div>
<div class="card"><h3>International Shipping</h3><p>Send parcels worldwide.</p></div>
<div class="card"><h3>Freight Services</h3><p>Large cargo and logistics solutions.</p></div>
<div class="card"><h3>Returns Management</h3><p>Manage shipment returns efficiently.</p></div>
</div>
</section>

<section id="tracking">
<h2 class="section-title">Advanced Shipment Tracking</h2>
<p>Track your shipment in real time using your tracking ID.</p>
<div class="track-box">
<input placeholder="Enter Tracking Number">
<button>Track Shipment</button>
</div>
</section>

<section id="gallery">
<h2 class="section-title">Photo Gallery</h2>
<div class="gallery">
<img src="https://images.unsplash.com/photo-1586528116311-ad8dd3c8310d">
<img src="https://images.unsplash.com/photo-1601582589907-f92af5ed9db8">
<img src="https://images.unsplash.com/photo-1553413077-190dd305871c">
<img src="https://images.unsplash.com/photo-1581091870627-3f1f4f0e0a5c">
</div>
</section>

<section>
<h2 class="section-title">Customer Reviews</h2>
<div class="reviews">
<div class="review">★★★★★ Very fast courier service in Pipli.</div>
<div class="review">★★★★★ Safe delivery and good customer support.</div>
<div class="review">★★★★★ Best logistics service near Kurukshetra.</div>
</div>
</section>

<section id="contact">
<h2 class="section-title">Contact Us</h2>
<div class="contact">
<div>
<p><b>Address:</b><br>42/5A Bhagwan Nagar Colony, Ram Mandir Gali<br>Near Sewa Singh Hospital, Pipli<br>Kurukshetra, Haryana, India</p>
<p><b>Working Hours:</b><br>Mon - Sat : 9:00 AM - 7:00 PM</p>
<p><b>Phone:</b> Your Phone Number</p>
</div>
<div>
<iframe src="https://maps.google.com/maps?q=pipli%20kurukshetra&t=&z=13&ie=UTF8&iwloc=&output=embed" width="100%" height="250" style="border:0"></iframe>
</div>
</div>
</section>

<footer>
<p>© 2026 ANITA LOGISTICS & SERVICES</p>
</footer>

</body>
</html>
