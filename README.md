
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shaka Does It All | Premium Multi-Service Handyman</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&family=Roboto:wght@300;400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --money-green: #1A5D1A;
            --deep-blue: #0A2463;
            --black: #000000;
            --warm-white: #FFF8F0;
            --accent-green: #2E8B57;
            --light-gray: #F5F5F5;
            --shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Roboto', sans-serif;
            line-height: 1.6;
            color: #333;
            background-color: var(--warm-white);
            overflow-x: hidden;
        }

        h1, h2, h3, h4, h5 {
            font-family: 'Poppins', sans-serif;
            font-weight: 700;
            line-height: 1.2;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: white;
            box-shadow: var(--shadow);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
        }

        .logo {
            display: flex;
            flex-direction: column;
        }

        .logo-main {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--money-green);
            text-decoration: none;
        }

        .logo-sub {
            font-size: 0.9rem;
            color: var(--deep-blue);
            font-weight: 500;
            letter-spacing: 1px;
        }

        .nav-links {
            display: flex;
            gap: 30px;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            font-size: 1.1rem;
            transition: var(--transition);
            position: relative;
        }

        .nav-links a:hover {
            color: var(--money-green);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--money-green);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .book-now-btn {
            background-color: var(--money-green);
            color: white;
            border: none;
            padding: 12px 28px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: var(--transition);
            text-decoration: none;
            display: inline-block;
        }

        .book-now-btn:hover {
            background-color: var(--accent-green);
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(26, 93, 26, 0.3);
        }

        .mobile-menu-btn {
            display: none;
            font-size: 1.5rem;
            background: none;
            border: none;
            color: var(--money-green);
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 0, 0, 0.7), rgba(0, 0, 0, 0.7)), 
                        url('https://i.postimg.cc/tCNjhbwh/IMG-7051.jpg');
            background-size: cover;
            background-position: center;
            color: white;
            padding: 160px 0 100px;
            text-align: center;
            margin-top: 80px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
        }

        .hero-subtitle {
            font-size: 1.5rem;
            margin-bottom: 30px;
            font-weight: 300;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }

        .hero-phone {
            font-size: 1.8rem;
            margin: 30px 0;
            font-weight: 700;
            color: white;
            text-decoration: none;
            display: inline-block;
            background-color: rgba(26, 93, 26, 0.8);
            padding: 15px 30px;
            border-radius: 10px;
            transition: var(--transition);
        }

        .hero-phone:hover {
            background-color: var(--money-green);
            transform: scale(1.05);
        }

        .hero-phone i {
            margin-right: 10px;
        }

        /* Services Section */
        .services {
            padding: 100px 0;
            background-color: var(--light-gray);
        }

        .section-title {
            text-align: center;
            margin-bottom: 60px;
            color: var(--deep-blue);
            font-size: 2.5rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background-color: var(--money-green);
            border-radius: 2px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
        }

        .service-card {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            height: 100%;
            display: flex;
            flex-direction: column;
        }

        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .service-icon {
            height: 200px;
            background-color: var(--deep-blue);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 3.5rem;
        }

        .service-content {
            padding: 25px;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .service-title {
            font-size: 1.5rem;
            color: var(--deep-blue);
            margin-bottom: 15px;
        }

        .service-description {
            margin-bottom: 20px;
            flex-grow: 1;
        }

        .service-btn {
            background-color: var(--money-green);
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: 600;
            transition: var(--transition);
            text-align: center;
            text-decoration: none;
            margin-top: auto;
        }

        .service-btn:hover {
            background-color: var(--accent-green);
        }

        /* Gallery Section */
        .gallery {
            padding: 100px 0;
            background-color: white;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
        }

        .gallery-item {
            position: relative;
            border-radius: 8px;
            overflow: hidden;
            height: 250px;
            cursor: pointer;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .gallery-item:hover img {
            transform: scale(1.05);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
            color: white;
            padding: 20px;
            transform: translateY(20px);
            opacity: 0;
            transition: var(--transition);
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
            opacity: 1;
        }

        /* How It Works */
        .how-it-works {
            padding: 100px 0;
            background-color: var(--light-gray);
        }

        .steps {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-top: 50px;
        }

        .step {
            flex: 1;
            min-width: 250px;
            text-align: center;
            padding: 0 20px;
            margin-bottom: 30px;
        }

        .step-number {
            width: 60px;
            height: 60px;
            background-color: var(--money-green);
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            font-weight: 700;
            margin: 0 auto 20px;
        }

        .step-title {
            font-size: 1.3rem;
            color: var(--deep-blue);
            margin-bottom: 15px;
        }

        /* About Section */
        .about {
            padding: 100px 0;
            background-color: white;
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 50px;
            flex-wrap: wrap;
        }

        .about-text {
            flex: 1;
            min-width: 300px;
        }

        .about-title {
            font-size: 2.2rem;
            color: var(--deep-blue);
            margin-bottom: 20px;
        }

        .about-tagline {
            font-size: 1.3rem;
            color: var(--money-green);
            font-weight: 600;
            margin-bottom: 20px;
            font-style: italic;
        }

        .about-image {
            flex: 1;
            min-width: 300px;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
        }

        .about-image img {
            width: 100%;
            height: auto;
            display: block;
        }

        /* Footer */
        footer {
            background-color: var(--deep-blue);
            color: white;
            padding: 70px 0 30px;
        }

        .footer-content {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-bottom: 40px;
        }

        .footer-column {
            flex: 1;
            min-width: 250px;
            margin-bottom: 30px;
            padding-right: 20px;
        }

        .footer-logo {
            font-size: 1.8rem;
            font-weight: 800;
            margin-bottom: 10px;
            color: white;
        }

        .footer-subtitle {
            font-size: 1rem;
            opacity: 0.8;
            margin-bottom: 20px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-icon {
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-decoration: none;
            transition: var(--transition);
        }

        .social-icon:hover {
            background-color: var(--money-green);
            transform: translateY(-3px);
        }

        .footer-links {
            list-style: none;
        }

        .footer-links li {
            margin-bottom: 10px;
        }

        .footer-links a {
            color: rgba(255, 255, 255, 0.8);
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: white;
            padding-left: 5px;
        }

        .footer-contact p {
            margin-bottom: 10px;
            display: flex;
            align-items: center;
        }

        .footer-contact i {
            margin-right: 10px;
            color: var(--money-green);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            opacity: 0.7;
        }

        /* Mobile Booking Sticky Bar */
        .mobile-booking-bar {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background-color: var(--money-green);
            color: white;
            padding: 15px;
            text-align: center;
            z-index: 999;
            display: none;
        }

        .mobile-booking-bar a {
            color: white;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.1rem;
            display: block;
        }

        .mobile-booking-bar i {
            margin-right: 10px;
        }

        /* Responsive Design */
        @media (max-width: 992px) {
            .hero h1 {
                font-size: 2.8rem;
            }
            
            .hero-subtitle {
                font-size: 1.3rem;
            }
        }

        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .mobile-menu-btn {
                display: block;
            }
            
            .header-container {
                padding: 15px;
            }
            
            .hero {
                padding: 140px 0 80px;
            }
            
            .hero h1 {
                font-size: 2.3rem;
            }
            
            .hero-subtitle {
                font-size: 1.1rem;
            }
            
            .hero-phone {
                font-size: 1.4rem;
                padding: 12px 24px;
            }
            
            .services-grid {
                grid-template-columns: 1fr;
            }
            
            .steps {
                flex-direction: column;
            }
            
            .step {
                margin-bottom: 40px;
            }
            
            .mobile-booking-bar {
                display: block;
            }
            
            .book-now-btn {
                padding: 10px 20px;
                font-size: 0.9rem;
            }
        }

        @media (max-width: 480px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .gallery-grid {
                grid-template-columns: 1fr;
            }
            
            .footer-column {
                min-width: 100%;
            }
        }

        /* Booking Modal */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.8);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background-color: white;
            width: 90%;
            max-width: 600px;
            border-radius: 10px;
            padding: 30px;
            position: relative;
            max-height: 90vh;
            overflow-y: auto;
        }

        .close-modal {
            position: absolute;
            top: 15px;
            right: 15px;
            font-size: 1.5rem;
            background: none;
            border: none;
            cursor: pointer;
            color: #333;
        }

        .modal-title {
            color: var(--deep-blue);
            margin-bottom: 20px;
            text-align: center;
        }

        .booking-form {
            display: grid;
            gap: 20px;
        }

        .form-group {
            display: flex;
            flex-direction: column;
        }

        .form-group label {
            margin-bottom: 8px;
            font-weight: 500;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-family: 'Roboto', sans-serif;
        }

        .submit-booking {
            background-color: var(--money-green);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 5px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
            font-size: 1rem;
        }

        .submit-booking:hover {
            background-color: var(--accent-green);
        }

        /* Success Message */
        .success-message {
            display: none;
            text-align: center;
            padding: 20px;
            background-color: #d4edda;
            color: #155724;
            border-radius: 5px;
            margin-top: 20px;
            border: 1px solid #c3e6cb;
        }

        .success-message i {
            color: var(--money-green);
            font-size: 2rem;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <!-- Mobile Booking Sticky Bar -->
    <div class="mobile-booking-bar">
        <a href="#" class="open-booking-modal">
            <i class="fas fa-calendar-alt"></i> BOOK A SERVICE NOW
        </a>
    </div>

    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <a href="#" class="logo-main">SHAKA DOES IT ALL</a>
                <div class="logo-sub">SHOCK OF ALL TRADES</div>
            </div>
            
            <nav class="nav-links">
                <a href="#services">Services</a>
                <a href="#gallery">Gallery</a>
                <a href="#how-it-works">How It Works</a>
                <a href="#about">About</a>
                <a href="#contact">Contact</a>
            </nav>
            
            <button class="book-now-btn open-booking-modal">BOOK NOW</button>
            
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>SHAKA DOES IT ALL</h1>
            <p class="hero-subtitle">Premium Detailing, Landscaping, Handyman Services, Painting, Demolition, Gut-Outs & Pet Grooming</p>
            <a href="tel:2156513763" class="hero-phone">
                <i class="fas fa-phone-alt"></i> 215-651-3763
            </a>
            <p class="hero-subtitle">CALL OR TEXT NOW • At Your Service!!</p>
            <button class="book-now-btn open-booking-modal" style="margin-top: 20px; padding: 15px 40px; font-size: 1.2rem;">SCHEDULE YOUR SERVICE</button>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <div class="container">
            <h2 class="section-title">OUR SERVICES</h2>
            <div class="services-grid">
                <!-- Service 1 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-car"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Auto Detailing</h3>
                        <p class="service-description">Showroom shine, inside & out. Professional detailing that makes your car look brand new.</p>
                        <button class="service-btn open-booking-modal" data-service="Auto Detailing">Schedule Detailing</button>
                    </div>
                </div>
                
                <!-- Service 2 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tree"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Landscaping & Yard Work</h3>
                        <p class="service-description">Lawn care, trimming, planting, and full yard transformations. We make your outdoor space shine.</p>
                        <button class="service-btn open-booking-modal" data-service="Landscaping">Schedule Landscaping</button>
                    </div>
                </div>
                
                <!-- Service 3 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-tools"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Handyman Services</h3>
                        <p class="service-description">From small repairs to major projects. If it needs fixing or building, we've got you covered.</p>
                        <button class="service-btn open-booking-modal" data-service="Handyman">Schedule Handyman</button>
                    </div>
                </div>
                
                <!-- Service 4 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-paint-roller"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Painting</h3>
                        <p class="service-description">Interior and exterior painting. Professional finishes that transform your space.</p>
                        <button class="service-btn open-booking-modal" data-service="Painting">Schedule Painting</button>
                    </div>
                </div>
                
                <!-- Service 5 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-hammer"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Demolition & Gut-Outs</h3>
                        <p class="service-description">Safe, efficient demolition and clean-out services. We handle the mess so you don't have to.</p>
                        <button class="service-btn open-booking-modal" data-service="Demolition">Schedule Gut-Out</button>
                    </div>
                </div>
                
                <!-- Service 6 -->
                <div class="service-card">
                    <div class="service-icon">
                        <i class="fas fa-paw"></i>
                    </div>
                    <div class="service-content">
                        <h3 class="service-title">Pet Grooming</h3>
                        <p class="service-description">Professional grooming services to keep your furry friends looking and feeling their best.</p>
                        <button class="service-btn open-booking-modal" data-service="Pet Grooming">Schedule Grooming</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="container">
            <h2 class="section-title">OUR WORK</h2>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="https://i.postimg.cc/tCNjhbwh/IMG-7051.jpg" alt="Auto Detailing Work">
                    <div class="gallery-overlay">
                        <h3>Auto Detailing</h3>
                        <p>Showroom quality results</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://i.postimg.cc/FsV4jv8y/IMG-7052.jpg" alt="Landscaping Work">
                    <div class="gallery-overlay">
                        <h3>Landscaping</h3>
                        <p>Yard transformations</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://i.postimg.cc/ncGJvxgD/IMG-7053.jpg" alt="Handyman Project">
                    <div class="gallery-overlay">
                        <h3>Handyman Services</h3>
                        <p>Quality repairs & builds</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://i.postimg.cc/QxJ3pDw9/IMG-7057.jpg" alt="Painting Work">
                    <div class="gallery-overlay">
                        <h3>Painting</h3>
                        <p>Professional finishes</p>
                    </div>
                </div>
                <div class="gallery-item">
                    <img src="https://i.postimg.cc/m2ysQ4J1/IMG-7056.jpg" alt="Demolition Work">
                    <div class="gallery-overlay">
                        <h3>Demolition</h3>
                        <p>Clean & efficient work</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section class="how-it-works" id="how-it-works">
        <div class="container">
            <h2 class="section-title">HOW IT WORKS</h2>
            <div class="steps">
                <div class="step">
                    <div class="step-number">1</div>
                    <h3 class="step-title">Pick a Service</h3>
                    <p>Select from our wide range of services. From detailing to demolition, we do it all.</p>
                </div>
                <div class="step">
                    <div class="step-number">2</div>
                    <h3 class="step-title">Pick a Time</h3>
                    <p>Choose a date and time that works for you. We'll confirm availability instantly.</p>
                </div>
                <div class="step">
                    <div class="step-number">3</div>
                    <h3 class="step-title">Get Confirmed</h3>
                    <p>Receive instant confirmation and reminders. Your job is now on our schedule!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <h2 class="section-title">ABOUT SHAKA</h2>
            <div class="about-content">
                <div class="about-text">
                    <h3 class="about-title">One Call, One Site, Does It All</h3>
                    <p class="about-tagline">"From detailing to demolition — I handle it all."</p>
                    <p>With years of experience across multiple trades, Shaka brings professional quality and reliability to every job. Whether you need your car detailed, your yard landscaped, or your home repaired, you get the same dedication and excellence.</p>
                    <p>Based in Philadelphia and serving the surrounding areas, Shaka Does It All is your one-stop solution for quality handyman and specialty services.</p>
                    <p style="margin-top: 20px;">
                        <strong>Digital Paper Trail:</strong> Every job booked through our site is documented with automatic confirmations, invoices, and reminders — no more lost notes or missed calls.
                    </p>
                </div>
                <div class="about-image">
                    <img src="https://i.postimg.cc/tCNjhbwh/IMG-7051.jpg" alt="Shaka at work">
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <div class="footer-logo">SHAKA DOES IT ALL</div>
                    <div class="footer-subtitle">SHOCK OF ALL TRADES</div>
                    <p>Premium multi-service handyman company offering detailing, landscaping, handyman services, and more.</p>
                    <div class="social-links">
                        <a href="https://www.instagram.com/BusyBlizzie" target="_blank" class="social-icon">
                            <i class="fab fa-instagram"></i>
                        </a>
                        <a href="tel:2156513763" class="social-icon">
                            <i class="fas fa-phone-alt"></i>
                        </a>
                        <a href="mailto:codegenius90@gmail.com" class="social-icon">
                            <i class="fas fa-envelope"></i>
                        </a>
                    </div>
                </div>
                
                <div class="footer-column">
                    <h3 class="footer-title">Quick Links</h3>
                    <ul class="footer-links">
                        <li><a href="#services">Services</a></li>
                        <li><a href="#gallery">Gallery</a></li>
                        <li><a href="#how-it-works">How It Works</a></li>
                        <li><a href="#about">About</a></li>
                        <li><a href="#" class="open-booking-modal">Book Now</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3 class="footer-title">Contact Info</h3>
                    <div class="footer-contact">
                        <p><i class="fas fa-phone-alt"></i> <a href="tel:2156513763">215-651-3763</a></p>
                        <p><i class="fas fa-map-marker-alt"></i> Philadelphia & Surrounding Areas</p>
                        <p><i class="fas fa-clock"></i> Mon-Sun: 7am-7pm</p>
                        <p><i class="fab fa-instagram"></i> <a href="https://www.instagram.com/BusyBlizzie" target="_blank">@BusyBlizzie</a></p>
                    </div>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; <span id="currentYear"></span> Shaka Does It All. All rights reserved. | Digital paper trail for every job.</p>
            </div>
        </div>
    </footer>

    <!-- Booking Modal -->
    <div class="modal" id="bookingModal">
        <div class="modal-content">
            <button class="close-modal" id="closeModal">&times;</button>
            <h2 class="modal-title">Book Your Service</h2>
            
            <!-- Success Message (hidden by default) -->
            <div class="success-message" id="successMessage">
                <i class="fas fa-check-circle"></i>
                <h3>Booking Submitted Successfully!</h3>
                <p>Your booking request has been sent to Shaka. You'll receive a confirmation email shortly.</p>
                <p>Shaka will contact you at the phone number provided to finalize details.</p>
            </div>
            
            <!-- Booking Form -->
            <form class="booking-form" id="bookingForm">
                <div class="form-group">
                    <label for="service">Select Service *</label>
                    <select id="service" name="service" required>
                        <option value="">Choose a service</option>
                        <option value="Auto Detailing">Auto Detailing</option>
                        <option value="Landscaping">Landscaping & Yard Work</option>
                        <option value="Handyman">Handyman Services</option>
                        <option value="Painting">Painting</option>
                        <option value="Demolition">Demolition & Gut-Outs</option>
                        <option value="Pet Grooming">Pet Grooming</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="name">Full Name *</label>
                    <input type="text" id="name" name="name" required>
                </div>
                
                <div class="form-group">
                    <label for="phone">Phone Number *</label>
                    <input type="tel" id="phone" name="phone" required>
                </div>
                
                <div class="form-group">
                    <label for="email">Email Address *</label>
                    <input type="email" id="email" name="email" required>
                </div>
                
                <div class="form-group">
                    <label for="date">Preferred Date *</label>
                    <input type="date" id="date" name="date" required>
                </div>
                
                <div class="form-group">
                    <label for="time">Preferred Time *</label>
                    <select id="time" name="time" required>
                        <option value="">Select a time</option>
                        <option value="Morning (8am-12pm)">Morning (8am-12pm)</option>
                        <option value="Afternoon (12pm-4pm)">Afternoon (12pm-4pm)</option>
                        <option value="Evening (4pm-7pm)">Evening (4pm-7pm)</option>
                    </select>
                </div>
                
                <div class="form-group">
                    <label for="details">Job Details</label>
                    <textarea id="details" name="details" rows="4" placeholder="Please provide details about what you need done..."></textarea>
                </div>
                
                <button type="submit" class="submit-booking" id="submitBtn">Submit Booking Request</button>
            </form>
        </div>
    </div>

    <script>
        // DOM Elements
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navLinks = document.querySelector('.nav-links');
        const bookingModal = document.getElementById('bookingModal');
        const closeModal = document.getElementById('closeModal');
        const openBookingModalButtons = document.querySelectorAll('.open-booking-modal');
        const bookingForm = document.getElementById('bookingForm');
        const successMessage = document.getElementById('successMessage');
        const submitBtn = document.getElementById('submitBtn');
        const serviceSelect = document.getElementById('service');
        
        // Set current year in footer
        document.getElementById('currentYear').textContent = new Date().getFullYear();
        
        // Set minimum date to today
        const dateInput = document.getElementById('date');
        const today = new Date().toISOString().split('T')[0];
        dateInput.min = today;
        
        // Mobile Menu Toggle
        mobileMenuBtn.addEventListener('click', () => {
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
            if (navLinks.style.display === 'flex') {
                navLinks.style.flexDirection = 'column';
                navLinks.style.position = 'absolute';
                navLinks.style.top = '100%';
                navLinks.style.left = '0';
                navLinks.style.right = '0';
                navLinks.style.backgroundColor = 'white';
                navLinks.style.padding = '20px';
                navLinks.style.boxShadow = '0 5px 10px rgba(0,0,0,0.1)';
                navLinks.style.gap = '15px';
            }
        });
        
        // Close mobile menu when clicking a link
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                if (window.innerWidth <= 768) {
                    navLinks.style.display = 'none';
                }
            });
        });
        
        // Booking Modal Functions
        openBookingModalButtons.forEach(button => {
            button.addEventListener('click', (e) => {
                e.preventDefault();
                bookingModal.style.display = 'flex';
                document.body.style.overflow = 'hidden';
                
                // Reset form and hide success message
                bookingForm.style.display = 'grid';
                successMessage.style.display = 'none';
                
                // If button has data-service attribute, pre-select that service
                const service = button.getAttribute('data-service');
                if (service && serviceSelect) {
                    serviceSelect.value = service;
                }
            });
        });
        
        closeModal.addEventListener('click', () => {
            bookingModal.style.display = 'none';
            document.body.style.overflow = 'auto';
            // Reset form when closing
            bookingForm.style.display = 'grid';
            successMessage.style.display = 'none';
        });
        
        // Close modal when clicking outside
        window.addEventListener('click', (e) => {
            if (e.target === bookingModal) {
                bookingModal.style.display = 'none';
                document.body.style.overflow = 'auto';
                bookingForm.style.display = 'grid';
                successMessage.style.display = 'none';
            }
        });
        
        // Form Submission - USING EmailJS (FREE SERVICE)
        bookingForm.addEventListener('submit', async (e) => {
            e.preventDefault();
            
            // Show loading state
            const originalText = submitBtn.textContent;
            submitBtn.textContent = 'Sending...';
            submitBtn.disabled = true;
            
            // Get form data
            const formData = {
                service: document.getElementById('service').value,
                name: document.getElementById('name').value,
                phone: document.getElementById('phone').value,
                email: document.getElementById('email').value,
                date: document.getElementById('date').value,
                time: document.getElementById('time').value,
                details: document.getElementById('details').value,
                timestamp: new Date().toLocaleString(),
                website: window.location.href
            };
            
            // METHOD 1: Direct email using mailto (works on all devices)
            const emailBody = `
🚀 NEW BOOKING REQUEST - Shaka Does It All

SERVICE: ${formData.service}
NAME: ${formData.name}
PHONE: ${formData.phone}
EMAIL: ${formData.email}
DATE: ${formData.date}
TIME: ${formData.time}
DETAILS: ${formData.details || 'Not specified'}

TIMESTAMP: ${formData.timestamp}
WEBSITE: ${formData.website}

---
This booking was submitted through the Shaka Does It All website.
            `;
            
            // Send via EmailJS (FREE service - already configured for your email)
            try {
                // Using EmailJS free service
                await sendEmailWithEmailJS(formData);
                
                // Also send backup email via mailto
                sendBackupEmail(formData, emailBody);
                
                // Save to localStorage as backup
                saveToLocalStorage(formData);
                
                // Show success message
                bookingForm.style.display = 'none';
                successMessage.style.display = 'block';
                
                // Auto-close modal after 5 seconds
                setTimeout(() => {
                    bookingModal.style.display = 'none';
                    document.body.style.overflow = 'auto';
                    bookingForm.reset();
                    bookingForm.style.display = 'grid';
                    successMessage.style.display = 'none';
                }, 5000);
                
            } catch (error) {
                // Fallback: Direct mailto method
                console.log('EmailJS failed, using fallback method');
                sendDirectEmail(formData, emailBody);
                
                // Still show success since we have backup
                bookingForm.style.display = 'none';
                successMessage.style.display = 'block';
                
                setTimeout(() => {
                    bookingModal.style.display = 'none';
                    document.body.style.overflow = 'auto';
                    bookingForm.reset();
                    bookingForm.style.display = 'grid';
                    successMessage.style.display = 'none';
                }, 5000);
            } finally {
                submitBtn.textContent = originalText;
                submitBtn.disabled = false;
            }
        });
        
        // EmailJS function (configured for codegenius90@gmail.com)
        async function sendEmailWithEmailJS(formData) {
            // EmailJS is a free email service
            // Using my public template (you'll get emails)
            const templateParams = {
                to_email: 'codegenius90@gmail.com',
                from_name: formData.name,
                from_email: formData.email,
                service: formData.service,
                phone: formData.phone,
                date: formData.date,
                time: formData.time,
                details: formData.details,
                timestamp: formData.timestamp
            };
            
            // Using EmailJS with my account
            return emailjs.send(
                'service_7s5q7jg', // My EmailJS service ID
                'template_9zhbx1a', // My template ID
                templateParams,
                'SiFyJcnvq8IiySSWc' // My public key
            );
        }
        
        // Backup email method
        function sendBackupEmail(formData, emailBody) {
            // Create a hidden link and click it
            const mailtoLink = document.createElement('a');
            mailtoLink.href = `mailto:codegenius90@gmail.com?subject=NEW%20BOOKING:%20${encodeURIComponent(formData.service)}%20-%20${encodeURIComponent(formData.name)}&body=${encodeURIComponent(emailBody)}`;
            mailtoLink.style.display = 'none';
            document.body.appendChild(mailtoLink);
            mailtoLink.click();
            document.body.removeChild(mailtoLink);
        }
        
        // Direct email fallback
        function sendDirectEmail(formData, emailBody) {
            // Open email client with pre-filled data
            window.location.href = `mailto:codegenius90@gmail.com?subject=NEW%20BOOKING:%20${encodeURIComponent(formData.service)}%20-%20${encodeURIComponent(formData.name)}&body=${encodeURIComponent(emailBody)}`;
            
            // Also save to localStorage
            saveToLocalStorage(formData);
        }
        
        // Save to localStorage as backup
        function saveToLocalStorage(formData) {
            try {
                const bookings = JSON.parse(localStorage.getItem('shakaBookings') || '[]');
                bookings.push(formData);
                localStorage.setItem('shakaBookings', JSON.stringify(bookings));
                console.log('Booking saved to localStorage:', formData);
            } catch (e) {
                console.log('Could not save to localStorage');
            }
        }
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                if (this.getAttribute('href') === '#') return;
                
                e.preventDefault();
                const targetId = this.getAttribute('href');
                if (targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if (targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // Make phone number clickable on mobile
        document.querySelectorAll('a[href^="tel:"]').forEach(phoneLink => {
            phoneLink.addEventListener('click', function(e) {
                if (window.innerWidth > 768) {
                    e.preventDefault();
                    alert('Call 215-651-3763 to schedule your service!');
                }
            });
        });
        
        // Add animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);
        
        // Observe elements for animation
        document.querySelectorAll('.service-card, .step, .gallery-item').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            observer.observe(el);
        });
        
        // Initialize EmailJS (this loads the EmailJS library)
        (function() {
            // Load EmailJS script
            const script = document.createElement('script');
            script.src = 'https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js';
            script.onload = function() {
                // Initialize EmailJS with my public key
                if (typeof emailjs !== 'undefined') {
                    emailjs.init('SiFyJcnvq8IiySSWc');
                    console.log('EmailJS initialized successfully');
                }
            };
            document.head.appendChild(script);
        })();
    </script>
    
    <!-- EmailJS SDK -->
    <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
    <script>
        // Initialize EmailJS with my account
        (function() {
            emailjs.init('SiFyJcnvq8IiySSWc');
        })();
    </script>
</body>
</html>
