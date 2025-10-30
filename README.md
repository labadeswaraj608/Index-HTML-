# Index-HTML-
Swaraj's CCTV solutions 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Swaraj's CCTV Solutions | Pune</title>
  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background-color: #0a0a0f;
      color: #f2f2f2;
    }

  <!-- Header -->
  <header>
    <h1>Swaraj's CCTV Solutions</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#products">Products</a>
      <a href="#contact">Contact</a>
    </navnav </header>

  <!-- Hero Section -->
  <section class="hero" id="home">
    <h2>Smart Security, Trusted by Pune</h2>
    <p>Professional CCTV solutions to protect your home, office, and business — your safety is our responsibility!</p>
    <button class="btn" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">
      Contact Us
    </button>
  </section>

  <!-- About -->
  <section id="about">
    <h2>About Us</h2>
    <p>
      <b>Swaraj's CCTV Solutions</b> is a professional security service provider based in Pune.
      We specialize in delivering modern surveillance systems that ensure safety and peace of mind for homes, offices, and industries.
      <br><br>
      With years of experience and skilled installation teams, we provide reliable, efficient, and 24/7 security system support.
    </p>
  </secsection  <!-- Services -->
  <section id="services">
    <h2>Our Services</h2>
    <div class="services">
      <div class="card">
        <h3>🔧 Installation</h3>
        <p>Professional and quick CCTV installation by our expert technicians.</p>
      </div>
      <div class="card">
        <h3>🛠️ Maintenance</h3>
        <p>Regular check-ups and maintenance to keep your system running smoothly.</p>
      </div>
      <div class="card">
        <h3>📡 Remote Monitoring</h3>
        <p>24x7 online monitoring and remote access support for your convenience.</p>
      </div>
    </div>
  </section>

  <!-- Products -->
  <section id="products">
    <h2>Our Products</h2>
    <div class="products">
      <div class="card">
        <h3>📷 Dome Cameras</h3>
        <p>High-resolution night vision cameras perfect for indoor use.</p>
      </div>
      <div class="card">
        <h3>🎥 Bullet Cameras</h3>
        <p>Outdoor cameras with weatherproof design and crystal-clear imaging.</p>
      </div>
      <div class="card">
        <h3>💾 DVR & NVR Systems</h3>
        <p>Secure digital recording and video management systems.</p>
      </div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="contact">
    <h2>Contact Us</h2>
    <form action="sendmail.php" method="POST">
      <input type="text" name="name" placeholder="Your Name" required>
      <input type="email" name="email" placeholder="Email Address" required>
      <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
      <button class="btn" type="submit">Send Message</button>
    </form>
    <p style="text-align:center;margin-top:20px;">📍 Pune, Maharashtra | ✉️ labadeswaraj608@gmail.com</p>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2025 Swaraj's CCTV Solutions | Designed with ❤️ in Pune</p>
  </footer>

</body>
</html>
