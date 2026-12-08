# Ex.05 Restaurant Website
# Date:25/11/2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
<html>
<head>
    <title>Food Paradise Restaurant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background-color: #fff8f0;
        }

        header {
            background-color: #8b0000;
            color: white;
            text-align: center;
            padding: 25px;
        }

        nav {
            background-color: #333;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-size: 18px;
        }

        nav a:hover {
            color: orange;
        }

        .banner {
            background-color: #ffcc99;
            text-align: center;
            padding: 40px;
        }

        .banner h2 {
            color: #8b0000;
            font-size: 32px;
        }

        .container {
            text-align: center;
            padding: 30px;
        }

        .food {
            display: inline-block;
            background-color: white;
            width: 220px;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 3px 8px #ccc;
        }

        .food img {
            width: 200px;
            height: 150px;
            object-fit: cover;
            border-radius: 10px;
        }

        .food h3 {
            color: #8b0000;
        }

        .price {
            color: green;
            font-weight: bold;
        }

        .services {
            background-color: #ffe4c4;
            text-align: center;
            padding: 30px;
        }

        .services p {
            font-size: 18px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

    <!-- Header -->
    <header>
        <h1>FOOD PARADISE</h1>
        <p>Delicious Food | Best Quality | Great Taste</p>
    </header>

    <!-- Navigation -->
    <nav>
        <a href="#home">Home</a>
        <a href="#menu">Menu</a>
        <a href="#services">Services</a>
        <a href="#contact">Contact</a>
    </nav>

    <!-- Home Section -->
    <section class="banner" id="home">
        <h2>Welcome to Food Paradise!</h2>
        <p>Enjoy delicious and fresh food with your family.</p>
    </section>

    <!-- Food Menu -->
    <section class="container" id="menu">

        <h2>Our Special Food Menu</h2>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=400"
            alt="Chicken Burger">
            <h3>Chicken Burger</h3>
            <p>Fresh and tasty burger.</p>
            <p class="price">₹150</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400"
            alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>Delicious cheese pizza.</p>
            <p class="price">₹250</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1633945274405-b6c8069047b0?w=400"
            alt="Chicken Biryani">
            <h3>Chicken Biryani</h3>
            <p>Traditional spicy biryani.</p>
            <p class="price">₹180</p>
        </div>

        <div class="food">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=400"
            alt="Chocolate Donut">
            <h3>Chocolate Donut</h3>
            <p>Sweet and delicious dessert.</p>
            <p class="price">₹80</p>
        </div>

    </section>

    <!-- Services -->
    <section class="services" id="services">

        <h2>Our Services</h2>

        <p>🍽️ Dine-In Service</p>
        <p>🚚 Home Delivery</p>
        <p>📦 Online Food Ordering</p>
        <p>🎉 Party and Event Catering</p>

    </section>

    <!-- Contact -->
    <section class="container" id="contact">

        <h2>Contact Us</h2>

        <p>📍 Chennai, Tamil Nadu</p>
        <p>📞 Phone: 9876543210</p>
        <p>✉️ Email: foodparadise@gmail.com</p>

    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 Food Paradise Restaurant</p>
        <p>Thank You! Visit Again.</p>
    </footer>

</body>
</html>

```
# OUTPUT:

<img width="1718" height="492" alt="Screenshot 2026-12-08 085817" src="https://github.com/user-attachments/assets/bdeb68d5-83e2-432c-8055-3212b0bb3f8f" />
<img width="1648" height="847" alt="Screenshot 2026-12-08 085842" src="https://github.com/user-attachments/assets/d5254212-5b5d-4e10-8891-12963c62fc3d" />
<img width="1547" height="407" alt="image" src="https://github.com/user-attachments/assets/8e1d0c85-b102-48b0-bd1e-637e544c168e" />

# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
