<!DOCTYPE html><html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Snackzilla - Chips & Biscuits</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }body {
        background-color: #fff8f0;
    }

    header {
        background-color: #ff6f00;
        color: white;
        padding: 20px;
        text-align: center;
    }

    nav {
        background-color: #ff8f00;
        padding: 10px;
        text-align: center;
    }

    nav a {
        color: white;
        text-decoration: none;
        margin: 0 15px;
        font-weight: bold;
    }

    nav a:hover {
        text-decoration: underline;
    }

    .hero {
        padding: 40px;
        text-align: center;
        background-color: #ffe0b2;
    }

    .hero h2 {
        margin-bottom: 15px;
    }

    .products {
        display: flex;
        justify-content: center;
        gap: 30px;
        padding: 40px;
        flex-wrap: wrap;
    }

    .card {
        background: white;
        border-radius: 10px;
        box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        width: 250px;
        padding: 20px;
        text-align: center;
    }

    .card img {
        width: 100%;
        border-radius: 10px;
    }

    .card h3 {
        margin: 15px 0 10px;
    }

    .card p {
        margin-bottom: 15px;
    }

    .card button {
        padding: 10px 15px;
        background-color: #ff6f00;
        color: white;
        border: none;
        border-radius: 5px;
        cursor: pointer;
    }

    .card button:hover {
        background-color: #e65100;
    }

    footer {
        background-color: #ff6f00;
        color: white;
        text-align: center;
        padding: 15px;
        margin-top: 30px;
    }
</style>

</head>
<body><header>
    <h1>Snackzilla</h1>
    <p>Delicious Chips & Crunchy Biscuits</p>
</header><nav>
    <a href="#">Home</a>
    <a href="#products">Products</a>
    <a href="#contact">Contact</a>
</nav><section class="hero">
    <h2>Welcome to Snackzilla</h2>
    <p>Enjoy the best quality chips and biscuits at affordable prices!</p>
</section><section id="products" class="products">
    <div class="card">
        <img src="https://via.placeholder.com/250x150" alt="Chips">
        <h3>Spicy Potato Chips</h3>
        <p>Crunchy and spicy chips for snack lovers.</p>
        <button>Buy Now</button>
    </div><div class="card">
    <img src="https://via.placeholder.com/250x150" alt="Biscuits">
    <h3>Chocolate Biscuits</h3>
    <p>Sweet and tasty biscuits with rich chocolate flavor.</p>
    <button>Buy Now</button>
</div>

<div class="card">
    <img src="https://via.placeholder.com/250x150" alt="Salted Chips">
    <h3>Salted Classic Chips</h3>
    <p>Lightly salted crispy potato chips.</p>
    <button>Buy Now</button>
</div>

</section><footer id="contact">
    <p>Contact us: tastybites@email.com | +91 9876543210</p>
    <p>© 2026 Snackzilla. All rights reserved.</p>
</footer></body>
</html>