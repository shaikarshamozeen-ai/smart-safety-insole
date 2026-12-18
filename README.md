# smart-safety-insole
An IoT-based Smart Safety Insole that detects emergency heel-tap patterns and sends SOS alerts with GPS location to trusted contacts using Bluetooth connectivity.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Safety Insole</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #07111f;
  color: white;
  line-height: 1.6;
}

header {
  background: #101f35;
  padding: 18px;
  text-align: center;
  position: sticky;
  top: 0;
}

header h2 {
  color: #38bdf8;
}

nav {
  margin-top: 10px;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 8px;
  font-size: 13px;
}

.hero {
  text-align: center;
  padding: 85px 20px;
  background: linear-gradient(135deg,#102b50,#07111f);
}

.hero h1 {
  font-size: 36px;
  color: #38bdf8;
  margin-bottom: 15px;
}

.hero p {
  max-width: 600px;
  margin: auto;
}

.btn {
  display: inline-block;
  margin-top: 25px;
  padding: 12px 25px;
  background: #0284c7;
  color: white;
  border-radius: 8px;
  text-decoration: none;
}

section {
  padding: 55px 20px;
  text-align: center;
}

section h2 {
  color: #38bdf8;
  margin-bottom: 20px;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
}

.card {
  background: #14243a;
  padding: 22px;
  border-radius: 12px;
  width: 250px;
  border: 1px solid #24415e;
}

.card h3 {
  color: #7dd3fc;
  margin-bottom: 10px;
}

.steps {
  max-width: 600px;
  margin: auto;
  text-align: left;
}

.steps p {
  background: #14243a;
  padding: 15px;
  margin: 10px;
  border-radius: 8px;
}

footer {
  text-align: center;
  padding: 25px;
  background: #101f35;
  color: #9ca3af;
}
</style>
</head>

<body>

<header>
  <h2>SMART SAFETY INSOLE</h2>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#features">Features</a>
    <a href="#working">Working</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>SMART SAFETY INSOLE</h1>
  <p>Your safety, one tap away.
  An innovative IoT-based wearable safety
  system designed to send emergency SOS alerts
  through discreet heel-tap patterns.</p>

  <a href="#about" class="btn">Explore Project</a>
</div>

<section id="about">
  <h2>About Our Project</h2>
  <p>
  Smart Safety Insole is an IoT-based personal
  safety system integrated into footwear.
  It detects a predefined sequence of heel taps
  and communicates an emergency alert to a
  connected smartphone.
  </p>
</section>

<section>
  <h2>Problem Statement</h2>
  <p>
  In emergency situations, reaching for a phone
  and manually calling for help may be difficult.
  A discreet and easily accessible emergency
  alert mechanism can help users seek assistance.
  </p>
</section>

<section id="features">
  <h2>Key Features</h2>

  <div class="cards">
    <div class="card">
      <h3>3-Tap SOS</h3>
      <p>Three rapid heel taps trigger an emergency alert.</p>
    </div>

    <div class="card">
      <h3>Bluetooth</h3>
      <p>Connects the insole system to a smartphone.</p>
    </div>

    <div class="card">
      <h3>GPS Location</h3>
      <p>The phone can provide location information in an SOS message.</p>
    </div>

    <div class="card">
      <h3>Discreet Design</h3>
      <p>Designed to work inside ordinary footwear.</p>
    </div>
  </div>
</section>

<section id="working">
  <h2>How It Works</h2>

  <div class="steps">
    <p>1. Heel taps are detected by pressure sensors.</p>
    <p>2. The controller checks the number and timing of taps.</p>
    <p>3. Three valid taps trigger the SOS event.</p>
    <p>4. Bluetooth communicates with the smartphone.</p>
    <p>5. The phone can send an SOS notification with GPS location to trusted contacts.</p>
  </div>
</section>

<section>
  <h2>Hardware Components</h2>

  <div class="cards">
    <div class="card">
      <h3>ESP32</h3>
      <p>Microcontroller for processing sensor signals.</p>
    </div>

    <div class="card">
      <h3>Piezo Sensors</h3>
      <p>Detect heel-tap pressure.</p>
    </div>

    <div class="card">
      <h3>Bluetooth</h3>
      <p>Wireless communication.</p>
    </div>

    <div class="card">
      <h3>Smartphone</h3>
      <p>Handles notifications and GPS location.</p>
    </div>
  </div>
</section>

<section>
  <h2>Future Scope</h2>
  <p>
  Future improvements include a compact insole,
  rechargeable battery, improved sensor accuracy,
  dedicated mobile application and real-time
  emergency notifications.
  </p>
</section>

<section id="contact">
  <h2>Project Information</h2>
  <p>Project: Smart Safety Insole</p>
  <p>Domain: Internet of Things (IoT)</p>
  <p>Department: CSE - Data Science</p>
  <p>Institution: KKR & KSR Institute of Technology and Sciences</p>
</section>

<footer>
  <p>© 2026 Smart Safety Insole | Student IoT Project</p>
  <p>Innovation for a Safer Tomorrow</p>
</footer>

</body>
</html>
