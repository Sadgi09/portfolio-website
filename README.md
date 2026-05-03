# portfolio-website
Personal portfolio website built using HTML and CSS, showcasing my journey as a PCM student preparing for Computer Science studies in Germany, along with my projects, skills, and learning progress.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Sadgi Singhal | Future CS Student</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: #0f172a;
    color: #e2e8f0;
}

/* Navbar */
nav {
    display: flex;
    justify-content: center;
    background: #020617;
    padding: 15px;
    position: sticky;
    top: 0;
}

nav a {
    color: #e2e8f0;
    margin: 0 15px;
    text-decoration: none;
    font-weight: 500;
}

nav a:hover {
    color: #38bdf8;
}

/* Hero Section */
.hero {
    text-align: center;
    padding: 80px 20px;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 10px;
}

.hero p {
    font-size: 18px;
    color: #94a3b8;
}

/* Sections */
section {
    max-width: 900px;
    margin: auto;
    padding: 50px 20px;
}

h2 {
    color: #38bdf8;
}

/* Cards */
.card {
    background: #020617;
    padding: 20px;
    margin: 15px 0;
    border-radius: 10px;
}

/* Skills */
.skills span {
    display: inline-block;
    background: #1e293b;
    padding: 8px 12px;
    margin: 5px;
    border-radius: 8px;
}

/* Footer */
footer {
    text-align: center;
    padding: 20px;
    background: #020617;
    color: #94a3b8;
}
</style>
</head>

<body>

<nav>
<a href="#about">About</a>
<a href="#journey">Journey</a>
<a href="#projects">Projects</a>
<a href="#skills">Skills</a>
<a href="#germany">Germany</a>
<a href="#contact">Contact</a>
</nav>

<div class="hero">
<h1>Sadgi Singhal</h1>
<p>Aspiring Computer Science Student | Germany 🇩🇪 | PCM + JEE</p>
</div>

<section id="about">
<h2>About Me</h2>
<div class="card">
<p>
I am a Class 12 PCM student currently preparing for JEE. I have a strong interest in 
mathematics, logical thinking, and technology. I am working towards pursuing a 
Computer Science degree in Germany and building a strong foundation in programming.
</p>
</div>
</section>

<section id="journey">
<h2>My Journey</h2>
<div class="card">
<ul>
<li> I use Python to solve problems and explore concepts </li>
<li>Built alot of websites</li>
<li>Preparing for JEE alongside school</li>
<li>Planning to learn Jupyter next</li>
</ul>
</div>
</section>

<section id="projects">
<h2>Projects</h2>

<div class="card">
<h3>🌐 Personal Portfolio Website</h3>
<p>Designed and developed using HTML & CSS to showcase my academic journey.</p>
</div>

<div class="card">
<h3>⚡ EV Wireless Charging Model</h3>
<p>Built using the concept of resonant wireless power transfer.</p>
</div>

</section>

<section id="skills">
<h2>Skills</h2>
<div class="skills">
<span>HTML</span>
<span>CSS</span>
<span>Problem Solving</span>
<span>Mathematics</span>
<span>Python</span>
<span>Physics Concepts</span>
<span>German (A1 - Beginner)</span>
</div>
</section>

<section id="germany">
<h2>Why Germany?</h2>
<div class="card">
<ul>
<li>World-class engineering education</li>
<li>Affordable public universities</li>
<li>Strong focus on practical learning</li>
<li>Global career opportunities</li>
</ul>
</div>
</section>

<section id="contact">
<h2>Contact</h2>
<div class="card">
<p>Email: sadgisinghal566@gmail.com</p>
</div>
</section>

<footer>
<p>© 2026 Sadgi Singhal | Future CS Student</p>
</footer>

</body>
</html>
