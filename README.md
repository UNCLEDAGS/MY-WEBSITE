<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation -->
    <nav>
        <h2>My Website</h2>

        <div class="links">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#register">Register</a>
            <a href="#contact">Contact</a>
        </div>
    </nav>

    <!-- Home -->
    <section id="home" class="hero">
        <h1>Welcome to My Website!</h1>
        <p>A simple website created with marion's bestfriend.</p>

        <a href="#register" class="button">Wannna Start?</a>
    </section>

    <!-- About -->
    <section id="about" class="section">
        <h2>About the Website</h2>
        <p>
            Welcome to our website! This is a simple website for registration.
            this is a activity that will passed to Ms. Cheery Tolentino.
        </p>
    </section>

    <!-- Registration -->
    <section id="register" class="section">
        <div class="form-box">

            <h2>Registration Form</h2>

            <form onsubmit="submitForm(event)">

                <label>Name</label>
                <input type="text" required>

                <label>Email</label>
                <input type="email" required>

                <label>Password</label>
                <input type="password" required>

                <label>Gender</label>

                <div class="options">
                    <label>
                        <input type="radio" name="gender" required>
                        Male
                    </label>

                    <label>
                        <input type="radio" name="gender">
                        Female
                    </label>
                </div>

                <label>Hobbies</label>

                <div class="options">
                    <label>
                        <input type="checkbox">
                        Reading
                    </label>

                    <label>
                        <input type="checkbox">
                        Music
                    </label>

                    <label>
                        <input type="checkbox">
                        Sports
                    </label>

                    <label>
                        <input type="checkbox">
                        Gaming
                    </label>
                </div>

                <label>Message / Comments</label>

                <textarea
                    placeholder="Write your message here..."
                    required></textarea>

                <button type="submit">
                    Submit
                </button>

            </form>

        </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="section contact">
        <h2>Contact Us</h2>
        <p>Email: fayewebsterlover@gmail.com</p>
        <p>Phone: 0912-6769-911</p>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 My Website</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>
