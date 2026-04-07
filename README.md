<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Tharun Naredla | Product Design Engineer</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Inter', sans-serif;
    }

    body {
      background: #0a0a0a;
      color: #fff;
      line-height: 1.6;
    }

    header {
      display: flex;
      justify-content: space-between;
      padding: 20px 50px;
      position: fixed;
      width: 100%;
      background: rgba(10,10,10,0.8);
      backdrop-filter: blur(10px);
      z-index: 1000;
    }

    header h1 {
      font-size: 18px;
      font-weight: 600;
    }

    nav a {
      color: #aaa;
      margin-left: 20px;
      text-decoration: none;
      transition: 0.3s;
    }

    nav a:hover {
      color: #fff;
    }

    section {
      padding: 100px 50px;
      max-width: 1200px;
      margin: auto;
    }

    .hero {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .hero h2 {
      font-size: 48px;
      font-weight: 700;
    }

    .hero span {
      color: #888;
    }

    .hero p {
      margin-top: 20px;
      max-width: 600px;
      color: #aaa;
    }

    .btn {
      margin-top: 30px;
      display: inline-block;
      padding: 10px 20px;
      border: 1px solid #fff;
      text-decoration: none;
      color: #fff;
      transition: 0.3s;
    }

    .btn:hover {
      background: #fff;
      color: #000;
    }

    h3 {
      font-size: 28px;
      margin-bottom: 20px;
    }

    .projects {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }

    .card {
      background: #111;
      border-radius: 10px;
      overflow: hidden;
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-5px);
    }

    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .card-content {
      padding: 15px;
    }

    .card-content h4 {
      margin-bottom: 10px;
    }

    .card-content p {
      color: #aaa;
      font-size: 14px;
    }

    footer {
      text-align: center;
      padding: 30px;
      color: #666;
    }

    @media(max-width:768px){
      header {
        padding: 20px;
      }

      section {
        padding: 80px 20px;
      }

      .hero h2 {
        font-size: 32px;
      }
    }
  </style>
</head>

<body>

<header>
  <h1>Tharun</h1>
  <nav>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero">
  <h2>Hi, I'm Tharun 👋<br>
    <span>Product Design Engineer</span>
  </h2>
  <p>
    I design and build real-world engineering products — from robotics and automation to mechanical systems and innovative machines.
  </p>
  <a href="#projects" class="btn">View Work</a>
</section>

<section id="about">
  <h3>About Me</h3>
  <p>
    I'm a Senior Product Design Engineer at Keystone Robotix, specializing in mechanical design, robotics, and product development.
    I’ve worked on drones, automation systems, and innovative machines like automated cooking systems.
  </p>
</section>

<section id="projects">
  <h3>Projects</h3>

  <div class="projects">

    <div class="card">
      <img src="images/project1.jpg" alt="">
      <div class="card-content">
        <h4>Mome - Cooking Machine</h4>
        <p>Automated food cooking system designed for precision and scalability.</p>
      </div>
    </div>

    <div class="card">
      <img src="images/project2.jpg" alt="">
      <div class="card-content">
        <h4>Drone Systems</h4>
        <p>Designed and built modular drones for multiple applications.</p>
      </div>
    </div>

    <div class="card">
      <img src="images/project3.jpg" alt="">
      <div class="card-content">
        <h4>Water Monitoring System</h4>
        <p>Real-time water level and quality monitoring solution.</p>
      </div>
    </div>

  </div>
</section>

<section id="contact">
  <h3>Contact</h3>
  <p>Email: yourmail@gmail.com</p>
  <p>LinkedIn: linkedin.com/in/tharun-naredla</p>
</section>

<footer>
  © 2026 Tharun Naredla
</footer>

</body>
</html>
