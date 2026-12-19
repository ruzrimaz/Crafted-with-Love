# Crafted-with-Love
Handmade Gifts

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Crafted with Love</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <h1>Crafted with Love</h1>
        <p>Handmade Gifts, Heartfelt Memories.</p>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <span>About Us</span>
        <span>Contact Us</span>
    </nav>

    <section class="hero">

        <h2>Make Every Occasion Special</h2>

        <p>
            Discover beautiful handmade gifts
            created with love and creativity.
        </p>

        <a href="#products" class="button">
            Explore Our Gifts
        </a>

    </section>

    <section class="intro">

        <h2>Welcome to Crafted with Love</h2>

        <p>
            Crafted with Love is a proposed handmade
            gift business in Sri Lanka. Our concept
            focuses on creative and personalised
            gifts for special occasions.
        </p>

    </section>

    <section id="products">

        <h2>Our Handmade Gifts</h2>

        <div class="products">

            <div class="card">
                <img src="images/cards.jpg"
                     alt="Handmade greeting cards">
                <h3>Greeting Cards</h3>
                <p>Creative cards for special occasions.</p>
            </div>

            <div class="card">
                <img src="images/flowers.jpg"
                     alt="Crochet flowers">
                <h3>Crochet Flowers</h3>
                <p>Beautiful handmade flower bouquets.</p>
            </div>

            <div class="card">
                <img src="images/giftbox.jpg"
                     alt="Personalised gift box">
                <h3>Gift Boxes</h3>
                <p>Personalised gifts for loved ones.</p>
            </div>

            <div class="card">
                <img src="images/bracelet.jpg"
                     alt="Handmade bracelets">
                <h3>Handmade Bracelets</h3>
                <p>Colourful and creative accessories.</p>
            </div>

            <div class="card">
                <img src="images/crafts.jpg"
                     alt="Decorative crafts">
                <h3>Decorative Crafts</h3>
                <p>Handmade items for your home.</p>
            </div>

        </div>

    </section>

    <section class="message">

        <h2>A Special Message for You</h2>

        <button onclick="showMessage()">
            Show Gift Message
        </button>

        <p id="giftMessage"></p>

    </section>

    <footer>

        <p>Crafted with Love</p>
        <p>Handmade Gifts, Heartfelt Memories.</p>
        <p>Student Web Development Project</p>
        <p>About and Contact pages are planned only.</p>

    </footer>

    <script src="script.js"></script>

</body>

</html>
