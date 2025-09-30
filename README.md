<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ConsultPro - Business Consulting Firm</title>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    /* Global Styles */
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Poppins', sans-serif; transition: 0.3s; }
    body { line-height: 1.6; scroll-behavior: smooth; background: var(--bg); color: var(--text); }
    a { text-decoration: none; color: inherit; }
    img { max-width: 100%; display: block; }
    :root {
      --bg: #ffffff; --text: #333; --primary: #0d3b66; --accent: #ffd700; --card: #f9f9f9;
    }
    body.dark { --bg: #121212; --text: #e0e0e0; --primary: #1a73e8; --accent: #ffd700; --card: #1e1e1e; }

    section { padding: 80px 0; opacity: 0; transform: translateY(50px); transition: all 0.8s ease; }
    section.visible { opacity: 1; transform: translateY(0); }

    /* Header */
    header { background: var(--primary); color: #fff; padding: 20px 0; position: sticky; top: 0; z-index: 1000; }
    .container { width: 90%; max-width: 1200px; margin: 0 auto; display: flex; justify-content: space-between; align-items: center; }
    nav ul { display: flex; gap: 20px; list-style: none; }
    nav ul li a { color: #fff; font-weight: 600; }
    nav ul li a:hover { color: var(--accent); }
    .theme-toggle { cursor: pointer; background: var(--accent); color: var(--primary); padding: 8px 15px; border-radius: 5px; font-weight: 600; }

    /* Hero */
    .hero { position: relative; height: 80vh; display: flex; align-items: center; justify-content: center; text-align: center; overflow: hidden; }
    .hero::before { content:""; position:absolute; top:0; left:0; width:100%; height:100%; background: linear-gradient(-45deg, #0d3b66, #1a73e8, #ffd700, #0d3b66); background-size: 400% 400%; animation: gradient 15s ease infinite; opacity:0.4; z-index:0; }
    .hero-content { position: relative; color: #fff; z-index:1; }
    .hero-content h1 { font-size: 3rem; margin-bottom: 20px; }
    .hero-content p { font-size: 1.2rem; margin-bottom: 30px; }
    .hero-content a { background: var(--accent); color: var(--primary); padding: 12px 30px; font-weight: 600; border-radius: 5px; }
    @keyframes gradient { 0%{background-position:0% 50%}50%{background-position:100% 50%}100%{background-position:0% 50%} }

    /* Cards */
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; }
    .card { background: var(--card); padding: 30px; border-radius: 10px; text-align: center; }
    .card:hover { transform: translateY(-5px); box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
    .card h3 { margin: 20px 0 10px; color: var(--primary); }
    .card p { color: var(--text); }

    /* Blog */
    .blog-post { background: var(--card); border-radius: 10px; overflow: hidden; }
    .blog-post img { width: 100%; height: 200px; object-fit: cover; }
    .blog-post-content { padding: 20px; }
    .blog-post-content h3 { margin-bottom: 10px; color: var(--primary); }
    .blog-post-content p { color: var(--text); font-size: 0.95rem; }

    /* Carousel */
    .carousel { position: relative; overflow: hidden; max-width: 900px; margin: 0 auto; }
    .carousel-track { display: flex; transition: transform 0.5s ease; }
    .testimonial { min-width: 100%; background: var(--card); padding:30px; border-radius:10px; text-align:center; }
    .carousel-buttons { display: flex; justify-content: center; gap: 20px; margin-top: 20px; }
    .carousel-buttons button { padding: 10px 20px; border: none; border-radius: 5px; background: var(--primary); color: #fff; cursor: pointer; }
    .carousel-buttons button:hover { background: #06283d; }

    /* Contact Form */
    .contact-form { max-width: 600px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }
    .contact-form input, .contact-form textarea { padding: 12px; border-radius: 5px; border: 1px solid #ccc; font-size: 1rem; background: var(--card); color: var(--text); }
    .contact-form button { background: var(--primary); color: #fff; padding: 12px; font-weight: 600; border: none; border-radius: 5px; cursor: pointer; }

    /* Footer */
    footer { background: var(--primary); color: #fff; padding: 40px 0; text-align: center; }
    footer a { color: var(--accent); margin: 0 10px; }

    /* Sticky CTA */
    .sticky-cta { position: fixed; bottom: 30px; right: 30px; background: var(--accent); color: var(--primary); padding: 15px 25px; border-radius: 50px; font-weight: 600; cursor: pointer; z-index:1000; }

    /* Newsletter Popup */
    .newsletter-popup { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); background: var(--primary); color: #fff; padding: 25px; border-radius: 10px; display: none; max-width: 400px; box-shadow: 0 4px 20px rgba(0,0,0,0.3); z-index: 1000; }
    .newsletter-popup input { width: 70%; padding: 10px; border-radius: 5px; border: none; margin-right: 10px; }
    .newsletter-popup button { padding: 10px 15px; background: var(--accent); color: var(--primary); border: none; border-radius: 5px; font-weight:600; }
    .newsletter-popup .close-popup { position: absolute; top: 10px; right: 15px; cursor: pointer; font-weight:bold; font-size:1.1rem; }

  </style>
</head>
<body>

  <!-- Header -->
  <header>
    <div class="container">
      <h2>ConsultPro</h2>
      <nav>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#blog">Blog</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <div class="theme-toggle" id="theme-toggle">Dark Mode</div>
    </div>
  </header>

  <!-- Hero -->
  <section class="hero" id="home">
    <div class="hero-content">
      <h1>Empowering Your Business to Grow</h1>
      <p>Strategic solutions, expert guidance, measurable results.</p>
      <a href="#contact">Book a Consultation</a>
    </div>
  </section>

  <!-- Services -->
  <section id="services">
    <h2>Our Services</h2>
    <div class="container grid">
      <div class="card"><h3>Strategy Consulting</h3><p>Actionable strategies to achieve your business goals.</p></div>
      <div class="card"><h3>Financial Advisory</h3><p>Optimize financial performance and manage risks effectively.</p></div>
      <div class="card"><h3>Market Analysis</h3><p>Comprehensive research to drive informed business decisions.</p></div>
      <div class="card"><h3>Operations Optimization</h3><p>Enhance productivity and efficiency across operations.</p></div>
    </div>
  </section>

  <!-- About -->
  <section id="about">
    <h2>About Us</h2>
    <div class="container grid">
      <div class="card"><h3>John Doe</h3><p>Founder & CEO with 15 years of consulting experience.</p></div>
      <div class="card"><h3>Jane Smith</h3><p>Senior Consultant specializing in strategy and finance.</p></div>
      <div class="card"><h3>Mark Johnson</h3><p>Market Analyst delivering data-driven insights to clients.</p></div>
    </div>
  </section>

  <!-- Blog -->
  <section id="blog">
    <h2>Latest Insights</h2>
    <div class="container grid">
      <div class="blog-post"><img src="https://images.unsplash.com/photo-1581093588401-7d1deba3e92e?w=800"><div class="blog-post-content"><h3>How to Improve Business Efficiency</h3><p>Discover practical strategies to optimize your business operations and increase productivity.</p></div></div>
      <div class="blog-post"><img src="https://images.unsplash.com/photo-1556761175-4b46a572b786?w=800"><div class="blog-post-content"><h3>Financial Planning for SMEs</h3><p>Key financial strategies for small and medium enterprises to thrive in competitive markets.</p></div></div>
    </div>
  </section>

  <!-- Testimonials -->
  <section id="testimonials">
    <h2>Client Testimonials</h2>
    <div class="carousel">
      <div class="carousel-track">
        <div class="testimonial card"><h3>Anna Lee</h3><p>"ConsultPro helped us streamline operations and boost revenue within months."</p></div>
        <div class="testimonial card"><h3>Michael Smith</h3><p>"The team’s market insights were invaluable for our business expansion."</p></div>
        <div class="testimonial card"><h3>Sophia Wong</h3><p>"Professional, responsive, and highly knowledgeable consultants."</p></div>
      </div>
      <div class="carousel-buttons"><button id="prev">Prev</button><button id="next">Next</button></div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact">
    <h2>Contact Us</h2>
    <div class="container">
      <form class="contact-form">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea rows="5" placeholder="Your Message" required></textarea>
        <button type="submit">Send Message</button>
      </form>
      <div style="margin-top:50px;">
        <h3>Our Location</h3>
        <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3960.1234567890!2d79.861244!3d6.927079!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x3ae2591c9b12345%3A0xabcdef123456!2sColombo%2C%20Sri%20Lanka!5e0!3m2!1sen!2sus!4v1600000000000!5m2!1sen!2sus" width="100%" height="300" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <p>&copy; 2025 ConsultPro. All rights reserved.</p>
    <div>
      <a href="#">LinkedIn</a><a href="#">Facebook</a><a href="#">Twitter</a>
    </div>
  </footer>

  <!-- Sticky CTA -->
  <div class="sticky-cta" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Book Consultation</div>

  <!-- Newsletter Popup -->
  <div class="newsletter-popup" id="newsletter-popup">
    <span class="close-popup" onclick="document.getElementById('newsletter-popup').style.display='none'">&times;</span>
    <p>Subscribe to our newsletter for insights & updates!</p>
    <input type="email" placeholder="Your Email">
    <button>Subscribe</button>
  </div>

  <script>
    // Theme Toggle
    const themeToggle = document.getElementById('theme-toggle');
    themeToggle.addEventListener('click', () => {
      document.body.classList.toggle('dark');
      themeToggle.textContent = document.body.classList.contains('dark') ? 'Light Mode' : 'Dark Mode';
    });

    // Scroll Animations
    const sections = document.querySelectorAll('section');
    const revealOnScroll = () => {
      const triggerBottom = window.innerHeight * 0.85;
      sections.forEach(section => {
        const top = section.getBoundingClientRect().top;
        if(top < triggerBottom) section.classList.add('visible');
      });
    };
    window.addEventListener('scroll', revealOnScroll);
    revealOnScroll();

    // Carousel
    const track = document.querySelector('.carousel-track');
    const slides = Array.from(track.children);
    const nextBtn = document.getElementById('next');
    const prevBtn = document.getElementById('prev');
    let index = 0;
    const updateCarousel = () => { track.style.transform = `translateX(-${index * 100}%)`; }
    nextBtn.addEventListener('click', () => { index = (index + 1) % slides.length; updateCarousel(); });
    prevBtn.addEventListener('click', () => { index = (index - 1 + slides.length) % slides.length; updateCarousel(); });

    // Newsletter Popup after 5s
    setTimeout(() => { document.getElementById('newsletter-popup').style.display = 'block'; }, 5000);
  </script>

</body>
</html>
