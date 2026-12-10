# Ex09 Event Registration Web Application
# Date:02/12/2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Event Registration</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f5f3ff;
            color: #252047;
        }

        /* Navigation Bar */
        header {
            background: #ffffff;
            padding: 20px 8%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 10px #ddd;
        }

        header h2 {
            color: #6c42c9;
        }

        nav a {
            text-decoration: none;
            color: #333;
            margin-left: 25px;
            font-weight: bold;
        }

        nav a:hover {
            color: #7949d8;
        }

        /* Home Section */
        .hero {
            text-align: center;
            padding: 90px 20px;
            background: linear-gradient(135deg, #7046cf, #a78bfa);
            color: white;
        }

        .hero h1 {
            font-size: 45px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            background: white;
            color: #7046cf;
            padding: 13px 28px;
            border-radius: 25px;
            text-decoration: none;
            font-weight: bold;
        }

        .btn:hover {
            background: #eee;
        }

        /* Event Details */
        .section {
            padding: 60px 10%;
            text-align: center;
        }

        .section h2 {
            font-size: 30px;
            margin-bottom: 25px;
            color: #7046cf;
        }

        .event-box {
            background: white;
            padding: 30px;
            border-radius: 15px;
            max-width: 750px;
            margin: auto;
            box-shadow: 0 4px 15px #ddd;
            line-height: 2;
        }

        .event-box p {
            font-size: 17px;
        }

        /* Registration Form */
        .registration {
            background: white;
            max-width: 600px;
            margin: 20px auto;
            padding: 35px;
            border-radius: 15px;
            box-shadow: 0 4px 15px #ddd;
        }

        .registration input,
        .registration select {
            width: 100%;
            padding: 13px;
            margin: 10px 0 18px;
            border: 1px solid #ccc;
            border-radius: 7px;
            font-size: 15px;
        }

        .registration label {
            display: block;
            text-align: left;
            font-weight: bold;
        }

        .registration button {
            width: 100%;
            padding: 14px;
            background: #7046cf;
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 17px;
            cursor: pointer;
        }

        .registration button:hover {
            background: #512da8;
        }

        #message {
            margin-top: 20px;
            color: green;
            font-weight: bold;
        }

        /* Footer */
        footer {
            background: #252047;
            color: white;
            text-align: center;
            padding: 22px;
            margin-top: 40px;
        }

        /* Responsive Design */
        @media(max-width: 600px) {
            header {
                flex-direction: column;
                gap: 15px;
            }

            nav a {
                margin: 8px;
                font-size: 13px;
            }

            .hero h1 {
                font-size: 30px;
            }

            .registration {
                margin: 15px;
            }
        }

    </style>
</head>

<body>

    <!-- Navigation -->
    <header>
        <h2>EventPro</h2>

        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#register">Register</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="hero" id="home">
        <h1>Welcome to TechFest 2026</h1>

        <p>Explore Innovation, Technology and Creativity!</p>

        <a href="#register" class="btn">Register Now</a>
    </section>

    <!-- About Section -->
    <section class="section" id="about">

        <h2>About The Event</h2>

        <div class="event-box">

            <p>
                TechFest 2026 is an exciting technical event
                organized for students to showcase their
                knowledge, creativity and innovative ideas.
            </p>

            <p><b>Event Date:</b> 20 December 2026</p>

            <p><b>Time:</b> 10:00 AM - 4:00 PM</p>

            <p><b>Venue:</b> College Auditorium</p>

            <p><b>Activities:</b> Coding, Quiz, Project Expo and Workshops</p>

            <p><b>Registration Fee:</b> Free</p>

        </div>

    </section>

    <!-- Registration Section -->
    <section class="section" id="register">

        <h2>Event Registration</h2>

        <div class="registration">

            <form id="registrationForm">

                <label>Full Name</label>
                <input type="text" id="name"
                placeholder="Enter your name" required>

                <label>Email Address</label>
                <input type="email" id="email"
                placeholder="Enter your email" required>

                <label>Phone Number</label>
                <input type="tel" id="phone"
                placeholder="Enter your phone number"
                pattern="[0-9]{10}" required>

                <label>Department</label>
                <select id="department" required>
                    <option value="">Select Department</option>
                    <option>CSE</option>
                    <option>IT</option>
                    <option>ECE</option>
                    <option>EEE</option>
                    <option>Mechanical</option>
                    <option>Other</option>
                </select>

                <label>Year of Study</label>
                <select id="year" required>
                    <option value="">Select Year</option>
                    <option>1st Year</option>
                    <option>2nd Year</option>
                    <option>3rd Year</option>
                    <option>4th Year</option>
                </select>

                <button type="submit">
                    Submit Registration
                </button>

            </form>

            <p id="message"></p>

        </div>

    </section>

    <!-- Footer -->
    <footer>
        <p>© 2026 EventPro | All Rights Reserved</p>
        <p>Contact: eventpro@gmail.com</p>
    </footer>

    <!-- JavaScript -->
    <script>

        document.getElementById("registrationForm")
        .addEventListener("submit", function(event) {

            event.preventDefault();

            let name = document.getElementById("name").value;

            let email = document.getElementById("email").value;

            let phone = document.getElementById("phone").value;

            let department = document.getElementById("department").value;

            let year = document.getElementById("year").value;

            document.getElementById("message").innerHTML =
            "Congratulations " + name +
            "! Your registration is successful.";

            alert("Registration Successful!");

            document.getElementById("registrationForm").reset();

        });

    </script>

</body>
</html>
```
# OUTPUT:

Home page:


![](image.png)



About page:


![](image-1.png)



Registration:


![](image-2.png)



# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
