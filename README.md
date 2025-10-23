<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NextGen Marketing | NXM</title>
  <link
    href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap"
    rel="stylesheet"
  />
  <script
    src="https://kit.fontawesome.com/a076d05399.js"
    crossorigin="anonymous"
  ></script>
  <style>
    body {
      margin: 0;
      font-family: "Poppins", sans-serif;
      background-color: #0a0a0a;
      color: white;
      overflow-x: hidden;
      scroll-behavior: smooth;
    }

    /* Navigation Bar */
    nav {
      position: fixed;
      top: 0;
      width: 100%;
      background-color: rgba(0, 0, 0, 0.85);
      display: flex;
      justify-content: center;
      gap: 30px;
      padding: 20px 0;
      z-index: 1000;
      border-bottom: 1px solid rgba(212, 175, 55, 0.2);
    }

    nav a {
      color: #d4af37;
      text-decoration: none;
      font-weight: 600;
      font-size: 1rem;
      transition: 0.3s;
    }

    nav a:hover {
      color: white;
      text-shadow: 0 0 10px #d4af37;
    }

    /* Header Section */
    header {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      background: radial-gradient(circle at center, #111 0%, #000 80%);
      position: relative;
    }

    .logo-small {
      font-size: 1.5rem;
      color: #d4af37;
      letter-spacing: 3px;
    }

    .logo-big {
      font-size: 5rem;
      font-weight: 700;
      background: linear-gradient(45deg, #d4af37, #b8860b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 0 30px rgba(212, 175, 55, 0.4);
      animation: glow 3s ease-in-out infinite alternate;
    }

    .reflection {
      color: rgba(212, 175, 55, 0.2);
      font-size: 2rem;
      margin-top: -1.5rem;
      transform: scaleY(-1);
      opacity: 0.5;
    }

    @keyframes glow {
      from {
        text-shadow: 0 0 20px rgba(212, 175, 55, 0.3);
      }
      to {
        text-shadow: 0 0 40px rgba(212, 175, 55, 0.8);
      }
    }

    .tagline {
      font-size: 1.3rem;
      color: #d4af37;
      margin-top: 1rem;
      opacity: 0;
      animation: fadeIn 2s ease forwards 2s;
    }

    @keyframes fadeIn {
      to {
        opacity: 1;
      }
    }

    .icons {
      position: absolute;
      width: 100%;
      height: 100%;
      top: 0;
      left: 0;
      z-index: 0;
    }

    .icons i {
      position: absolute;
      color: rgba(212, 175, 55, 0.1);
      font-size: 2.5rem;
      animation: float 10s linear infinite;
    }

    @keyframes float {
      0% {
        transform: translateY(0) rotate(0deg);
      }
      50% {
        transform: translateY(-20px) rotate(20deg);
      }
      100% {
        transform: translateY(0) rotate(0deg);
      }
    }

    section {
      padding: 100px 20px;
      text-align: center;
      background-color: #0a0a0a;
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
      opacity: 0;
      transform: translateY(40px);
      transition: all 1s ease;
    }

    section.visible {
      opacity: 1;
      transform: translateY(0);
    }

    h2 {
      color: #d4af37;
      font-size: 2.5rem;
      margin-bottom: 30px;
    }

    p,
    li {
      color: #ccc;
      max-width: 900px;
      margin: 0 auto;
      line-height: 1.8;
      font-size: 1.1rem;
    }

    ul {
      list-style: none;
      padding: 0;
    }

    ul li::before {
      content: "•";
      color: #d4af37;
      font-weight: bold;
      display: inline-block;
      width: 1em;
      margin-left: -1em;
    }

    button {
      background: linear-gradient(45deg, #d4af37, #b8860b);
      color: black;
      font-weight: 600;
      padding: 12px 28px;
      border: none;
      border-radius: 30px;
      margin-top: 30px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      transform: scale(1.05);
      box-shadow: 0 0 20px rgba(212, 175, 55, 0.6);
    }

    footer {
      background-color: #000;
      text-align: center;
      padding: 40px;
      color: #777;
    }
  </style>
</head>
<body>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <header id="home">
    <div class="icons">
      <i class="fab fa-facebook" style="top:10%; left:15%; animation-delay:0s;"></i>
      <i class="fab fa-instagram" style="top:30%; left:70%; animation-delay:2s;"></i>
      <i class="fab fa-tiktok" style="top:60%; left:40%; animation-delay:4s;"></i>
      <i class="fab fa-linkedin" style="top:80%; left:20%; animation-delay:1s;"></i>
      <i class="fab fa-snapchat" style="top:50%; left:80%; animation-delay:3s;"></i>
    </div>

    <div class="logo-small">NextGen Marketing</div>
    <div class="logo-big">NXM</div>
    <div class="reflection">NXM</div>
    <div class="tagline">Smart Growth Through Digital Power</div>
    <button onclick="document.querySelector('#contact').scrollIntoView

({behavior:'smooth'})">
      Let's Grow Your Business
    </button>
  </header>

  <section id="about">
    <h2>About Us</h2>
    <p>NextGen Marketing (NXM) is a UAE-based digital marketing agency helping small and 

medium-sized businesses grow online. We create strategies that bring real results — more 

leads, visibility, and engagement — at affordable costs. Whether you are a café, clinic, 

shop, or startup, we make your business shine on every digital platform.</p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <ul>
      <li><strong>Social Media Marketing:</strong> Campaigns on Facebook, Instagram, 

TikTok, LinkedIn, Snapchat & WhatsApp. We handle everything from design to launch.</li>
      <li><strong>Google Ads & SEO:</strong> Appear on top of Google search and maps, so 

customers can find you first.</li>
      <li><strong>Creative Design:</strong> Eye-catching visuals, posters, reels, and 

videos following platform guidelines.</li>
      <li><strong>Website Development:</strong> Fast, professional, and mobile-friendly 

websites for your business.</li>
      <li><strong>Video Editing:</strong> Short, attractive clips for social media 

engagement.</li>
      <li><strong>Branding:</strong> Logo, color palette, and social templates for a 

consistent identity.</li>
    </ul>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>We’d love to help your business grow. Get in touch for a free consultation!</p>
    <p>📞 +971 566670696<br />
      ✉️ nextgenmarketing.nxt@gmail.com<br />
      🌐 www.nextenmarketing.ae</p>
    <button>Get Your Free Marketing Plan</button>
  </section>

  <footer>
    <p>© 2025 NextGen Marketing (NXM). All Rights Reserved.</p>
  </footer>

  <script>
    // Scroll animation
    const sections = document.querySelectorAll(\"section\");
    const reveal = () => {
      sections.forEach((section) => {
        const top = section.getBoundingClientRect().top;
        if (top < window.innerHeight - 100) {
          section.classList.add(\"visible\");
        }
      });
    };
    window.addEventListener(\"scroll\", reveal);
    reveal();
  </script>
</body>
</html>
