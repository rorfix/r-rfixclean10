<!DOCTYPE html>
<html lang="sv">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Rörfix Clean</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <div class="container">
      <h1>Rörfix Clean</h1>
      <nav>
        <ul>
          <li><a href="#home">Hem</a></li>
          <li><a href="#about">Om Oss</a></li>
          <li><a href="#services">Tjänster</a></li>
          <li><a href="#contact">Kontakt</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <section id="home" class="hero">
    <div class="container">
      <h2>Professionell rörservice & städning</h2>
      <p>Vi erbjuder kvalitativ rörmokar- och städtjänster för företag och privatpersoner.</p>
    </div>
  </section>

  <section id="about">
    <div class="container">
      <h2>Om Oss</h2>
      <p>Rörfix Clean är ett litet företag med stort hjärta. Vi är experter på rörmokeri och städning – med fokus på pålitlighet, snabb service och nöjda kunder.</p>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <h2>Våra Tjänster</h2>
      <ul class="services-list">
        <li>🔧 Rörservice & VVS</li>
        <li>🧽 Hemstädning & Flyttstäd</li>
        <li>🏢 Kontorsstädning</li>
        <li>🛠️ Jour & Akutservice</li>
      </ul>
    </div>
  </section>

  <section id="contact">
    <div class="container">
      <h2>Kontakta Oss</h2>
      <form id="contact-form">
        <input type="text" name="name" placeholder="Ditt namn" required />
        <input type="email" name="email" placeholder="Din e-post" required />
        <textarea name="message" placeholder="Meddelande" required></textarea>
        <button type="submit">Skicka</button>
      </form>
    </div>
  </section>

  <footer>
    <div class="container">
      <p>&copy; 2025 Rörfix Clean. Alla rättigheter förbehållna.</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
  background-color: #f4f4f4;
}

.container {
  width: 90%;
  max-width: 1000px;
  margin: auto;
  padding: 20px 0;
}

header {
  background: #005b96;
  color: white;
  padding: 20px 0;
}

header h1 {
  text-align: center;
  margin-bottom: 10px;
}

nav ul {
  display: flex;
  justify-content: center;
  list-style: none;
  gap: 20px;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

.hero {
  background: url('https://source.unsplash.com/1600x600/?plumbing,cleaning') no-repeat center center/cover;
  color: white;
  padding: 100px 0;
  text-align: center;
}

section {
  padding: 40px 0;
}

.services-list {
  list-style: none;
  padding: 0;
  margin: 20px 0;
}

.services-list li {
  background: #e8e8e8;
  margin-bottom: 10px;
  padding: 10px;
  border-left: 5px solid #005b96;
}

form input,
form textarea {
  width: 100%;
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
}

form button {
  background: #005b96;
  color: white;
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}

form button:hover {
  background: #004070;
}

footer {
  background: #333;
  color: white;
  text-align: center;
  padding: 15px 0;
}
document.getElementById('contact-form').addEventListener('submit', function (e) {
  e.preventDefault();
  alert('Tack för ditt meddelande! Vi hör av oss snart.');
  this.reset();
});
