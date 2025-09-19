<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Burger House</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <nav>
            <h1>Burger House</h1>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    
    <section id="home" class="hero">
        <h2>Welcome to Burger House</h2>
        <p>The juiciest burgers in town, made fresh every day!</p>
        <a href="#menu" class="cta-btn">See Our Menu</a>
    </section>
    
    <section id="menu">
        <h2>Our Menu</h2>
        <div class="menu-items">
            <div class="menu-item">
                <img src="burger1.jpg" alt="Classic Burger">
                <h3>Classic Burger</h3>
                <p>Beef patty, cheddar cheese, lettuce, tomato, onion, house sauce.</p>
                <span>$7.99</span>
            </div>
            <div class="menu-item">
                <img src="burger2.jpg" alt="Cheese Burger">
                <h3>Cheese Burger</h3>
                <p>Beef patty, double cheddar, pickles, ketchup, mustard.</p>
                <span>$8.49</span>
            </div>
            <div class="menu-item">
                <img src="burger3.jpg" alt="Veggie Burger">
                <h3>Veggie Burger</h3>
                <p>Grilled veggie patty, lettuce, tomato, vegan mayo, pickles.</p>
                <span>$7.49</span>
            </div>
        </div>
    </section>
    
    <section id="about">
        <h2>About Us</h2>
        <p>
            Burger House is a family-owned restaurant serving the best burgers since 2005. We use fresh ingredients and our secret house sauce to create unforgettable flavors.
        </p>
    </section>
    
    <section id="contact">
        <h2>Contact Us</h2>
        <form id="contact-form">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="email" placeholder="Your Email" required>
            <textarea name="message" rows="4" placeholder="Your Message" required></textarea>
            <button type="submit">Send Message</button>
        </form>
        <p id="form-msg"></p>
    </section>
    
    <footer>
        <p>&copy; 2025 Burger House. All rights reserved.</p>
    </footer>
    <script src="script.js"></script>
</body>
</html>
