<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MediCare 3D - Premium Medical Store</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;500;600;700&family=Raleway:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #0d6efd;
            --secondary: #6c757d;
            --accent: #20c997;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #198754;
            --danger: #dc3545;
            --warning: #ffc107;
            --info: #0dcaf0;
            --radius: 12px;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            --transition: all 0.4s ease;
        }

        body {
            font-family: 'Raleway', sans-serif;
            background: linear-gradient(135deg, #f0f8ff 0%, #e6f7ff 100%);
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
            perspective: 1000px;
            min-height: 100vh;
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Header Styles */
        header {
            background: rgba(255, 255, 255, 0.95);
            box-shadow: var(--shadow);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            transform: translateZ(20px);
            transition: var(--transition);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 15px;
            transform: translateZ(30px);
        }

        .logo i {
            font-size: 2.5rem;
            color: var(--primary);
        }

        .logo h1 {
            font-family: 'Montserrat', sans-serif;
            font-weight: 700;
            font-size: 1.8rem;
            color: var(--primary);
        }

        .logo span {
            color: var(--accent);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 30px;
        }

        nav a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 600;
            font-size: 1.1rem;
            transition: var(--transition);
            position: relative;
            padding: 5px 0;
        }

        nav a:after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: 0;
            left: 0;
            background: var(--accent);
            transition: var(--transition);
        }

        nav a:hover {
            color: var(--primary);
        }

        nav a:hover:after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            padding: 150px 0 100px;
            text-align: center;
            position: relative;
            overflow: hidden;
            transform-style: preserve-3d;
        }

        .hero::before {
            content: '';
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: radial-gradient(circle, var(--primary) 0%, transparent 70%);
            top: -150px;
            right: -100px;
            opacity: 0.15;
            transform: translateZ(-50px);
        }

        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
            transform: translateZ(40px);
        }

        .hero h2 {
            font-size: 3.5rem;
            font-weight: 700;
            margin-bottom: 20px;
            color: var(--dark);
            font-family: 'Montserrat', sans-serif;
        }

        .hero p {
            font-size: 1.4rem;
            margin-bottom: 40px;
            color: var(--secondary);
        }

        .btn {
            display: inline-block;
            padding: 14px 32px;
            background: var(--primary);
            color: white;
            border-radius: var(--radius);
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: var(--transition);
            border: 2px solid var(--primary);
            cursor: pointer;
            transform: translateZ(20px);
        }

        .btn:hover {
            background: transparent;
            color: var(--primary);
            transform: translateY(-5px) scale(1.05) translateZ(30px);
            box-shadow: 0 15px 30px rgba(13, 110, 253, 0.2);
        }

        .btn-accent {
            background: var(--accent);
            border-color: var(--accent);
        }

        .btn-accent:hover {
            color: var(--accent);
        }

        /* 3D Cards */
        .card-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin: 60px 0;
        }

        .card {
            background: rgba(255, 255, 255, 0.9);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            padding: 30px;
            transition: var(--transition);
            transform-style: preserve-3d;
            position: relative;
            overflow: hidden;
            transform: translateZ(20px);
        }

        .card:hover {
            transform: translateY(-10px) rotateY(5deg) translateZ(30px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
        }

        .card i {
            font-size: 3rem;
            color: var(--primary);
            margin-bottom: 20px;
        }

        .card h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .card p {
            color: var(--secondary);
            margin-bottom: 20px;
        }

        /* Owner Section */
        .owner-section {
            background: white;
            padding: 80px 0;
            border-radius: var(--radius);
            margin: 60px 0;
            box-shadow: var(--shadow);
            transform: translateZ(20px);
        }

        .owner-container {
            display: flex;
            align-items: center;
            gap: 50px;
        }

        .owner-img {
            flex: 1;
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transform: rotateY(-10deg) translateZ(30px);
            transition: var(--transition);
        }

        .owner-img:hover {
            transform: rotateY(0) translateZ(40px);
        }

        .owner-img img {
            width: 100%;
            display: block;
        }

        .owner-info {
            flex: 1;
        }

        .owner-info h2 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            color: var(--dark);
        }

        .owner-info p {
            margin-bottom: 15px;
            font-size: 1.1rem;
        }

        .owner-contact {
            margin-top: 30px;
        }

        .owner-contact div {
            display: flex;
            align-items: center;
            gap: 15px;
            margin-bottom: 15px;
        }

        /* Store Info */
        .store-info {
            background: linear-gradient(135deg, var(--primary) 0%, var(--info) 100%);
            color: white;
            padding: 80px 0;
            border-radius: var(--radius);
            margin: 60px 0;
            transform: translateZ(20px);
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .info-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 30px;
            border-radius: var(--radius);
            backdrop-filter: blur(10px);
            transform: translateZ(30px);
            transition: var(--transition);
        }

        .info-item:hover {
            transform: translateY(-10px) translateZ(40px);
            background: rgba(255, 255, 255, 0.2);
        }

        .info-item i {
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .info-item h3 {
            font-size: 1.8rem;
            margin-bottom: 15px;
        }

        /* Appointment Section */
        .appointment {
            background: white;
            padding: 80px 0;
            border-radius: var(--radius);
            margin: 60px 0;
            box-shadow: var(--shadow);
            transform: translateZ(20px);
        }

        .section-header {
            text-align: center;
            margin-bottom: 50px;
        }

        .section-header h2 {
            font-size: 2.8rem;
            margin-bottom: 15px;
            color: var(--dark);
        }

        .section-header p {
            font-size: 1.2rem;
            color: var(--secondary);
            max-width: 700px;
            margin: 0 auto;
        }

        .appointment-form {
            max-width: 700px;
            margin: 0 auto;
            background: var(--light);
            padding: 40px;
            border-radius: var(--radius);
        }

        .form-group {
            margin-bottom: 25px;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: var(--dark);
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 14px;
            border: 2px solid #e0e0e0;
            border-radius: var(--radius);
            font-size: 1rem;
            transition: var(--transition);
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(13, 110, 253, 0.2);
        }

        /* Map Section */
        .map-section {
            padding: 60px 0;
            transform: translateZ(20px);
        }
        
        .map-container {
            height: 450px;
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transform: rotateX(5deg) translateZ(30px);
            transition: var(--transition);
        }
        
        .map-container:hover {
            transform: rotateX(0) translateZ(40px);
        }
        
        .map-placeholder {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            font-weight: 600;
            text-align: center;
            padding: 20px;
        }

        /* Prescriptions Section */
        .prescriptions {
            background: var(--light);
            padding: 80px 0;
            border-radius: var(--radius);
            margin: 60px 0;
            box-shadow: var(--shadow);
            transform: translateZ(20px);
        }
        
        .prescription-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .prescription-card {
            background: white;
            border-radius: var(--radius);
            padding: 25px;
            box-shadow: var(--shadow);
            transform: translateZ(20px);
            transition: var(--transition);
            border-left: 5px solid var(--accent);
        }
        
        .prescription-card:hover {
            transform: translateY(-10px) translateZ(30px);
        }
        
        .prescription-header {
            display: flex;
            justify-content: space-between;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .prescription-header h3 {
            font-size: 1.4rem;
        }
        
        .prescription-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }
        
        .prescription-details div {
            margin-bottom: 10px;
        }
        
        .status {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
        }
        
        .status.active {
            background: rgba(25, 135, 84, 0.15);
            color: var(--success);
        }
        
        .status.refill {
            background: rgba(255, 193, 7, 0.15);
            color: var(--warning);
        }
        
        .status.completed {
            background: rgba(220, 53, 69, 0.15);
            color: var(--danger);
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 60px 0 20px;
            transform: translateZ(20px);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-col h3 {
            font-size: 1.5rem;
            margin-bottom: 25px;
            position: relative;
        }

        .footer-col h3::after {
            content: '';
            position: absolute;
            width: 50px;
            height: 3px;
            background: var(--accent);
            bottom: -10px;
            left: 0;
        }

        .footer-col ul {
            list-style: none;
        }

        .footer-col ul li {
            margin-bottom: 15px;
        }

        .footer-col ul li a {
            color: #ddd;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-col ul li a:hover {
            color: var(--accent);
            padding-left: 5px;
        }

        .social-links {
            display: flex;
            gap: 15px;
            margin-top: 20px;
        }

        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background: rgba(255, 255, 255, 0.1);
            color: white;
            border-radius: 50%;
            transition: var(--transition);
        }

        .social-links a:hover {
            background: var(--accent);
            transform: translateY(-5px);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            font-size: 0.9rem;
            color: #aaa;
        }

        /* Responsive */
        @media (max-width: 992px) {
            .hero h2 {
                font-size: 2.8rem;
            }
            
            .owner-container {
                flex-direction: column;
            }
            
            .owner-img {
                max-width: 400px;
            }
        }

        @media (max-width: 768px) {
            nav ul {
                display: none;
            }
            
            .hero {
                padding: 120px 0 80px;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <i class="fas fa-heartbeat"></i>
                <h1>Medi<span>Care</span> 3D</h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#owner">Owner</a></li>
                    <li><a href="#info">Store Info</a></li>
                    <li><a href="#appointment">Appointment</a></li>
                    <li><a href="#prescriptions">Prescriptions</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container">
            <div class="hero-content">
                <h2>Your Trusted Healthcare Partner</h2>
                <p>Providing quality medicines and healthcare solutions with compassion and expertise since 2005</p>
                <div class="hero-buttons">
                    <a href="#appointment" class="btn">Book Appointment</a>
                    <a href="#prescriptions" class="btn btn-accent">View Prescriptions</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Services Cards -->
    <section class="container">
        <div class="card-container">
            <div class="card">
                <i class="fas fa-prescription-bottle-alt"></i>
                <h3>Prescription Medicines</h3>
                <p>Wide range of prescription medications from trusted pharmaceutical companies.</p>
                <a href="#" class="btn">Learn More</a>
            </div>
            
            <div class="card">
                <i class="fas fa-heart"></i>
                <h3>Health Checkups</h3>
                <p>Regular health screenings and checkups to monitor your wellbeing.</p>
                <a href="#" class="btn">Learn More</a>
            </div>
            
            <div class="card">
                <i class="fas fa-calendar-check"></i>
                <h3>Online Appointment</h3>
                <p>Book consultations with our pharmacists and healthcare professionals online.</p>
                <a href="#appointment" class="btn">Book Now</a>
            </div>
        </div>
    </section>

    <!-- Owner Section -->
    <section class="owner-section" id="owner">
        <div class="container owner-container">
            <div class="owner-img">
                <img src="https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=600&h=600&q=80" alt="">
            </div>
            <div class="owner-info">
                <h2>Dr. HARISHANKAR CHAUHAN </h2>
                <p>With over 5 years of experience in pharmaceutical care, Dr. chauhan founded MediCare with a vision to provide personalized healthcare solutions to our community.</p>
                <p>She holds a Doctor of Pharmacy degree from Medical collage and is a certified diabetes educator and immunization specialist.</p>
                <div class="owner-contact">
                    <div>
                        <i class="fas fa-envelope"></i>
                        <span>chauhan.harishankar@gmail.com</span>
                    </div>
                    <div>
                        <i class="fas fa-phone"></i>
                        <span>7720970826</span>
                    </div>
                    <div>
                        <i class="fas fa-certificate"></i>
                        <span>Licensed Pharmacist #PH123456</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Store Information -->
    <section class="store-info" id="info">
        <div class="container">
            <div class="info-grid">
                <div class="info-item">
                    <i class="fas fa-clock"></i>
                    <h3>Opening Hours</h3>
                    <p>Monday - Friday: 8:00 AM - 9:00 PM</p>
                    <p>Saturday: 9:00 AM - 7:00 PM</p>
                    <p>Sunday: 10:00 AM - 5:00 PM</p>
                </div>
                
                <div class="info-item">
                    <i class="fas fa-map-marker-alt"></i>
                    <h3>Our Location</h3>
                    <p>Gaighat near shiv mandir</p>
                    <p>Medical District, NY 10001</p>
                    <p>uttar pradesh (ballia)</p>
                    <a href="#" class="btn btn-accent">Get Directions</a>
                </div>
                
                <div class="info-item">
                    <i class="fas fa-phone-alt"></i>
                    <h3>Contact Us</h3>
                    <p>Phone: 7720970826</p>
                    <p>Emergency: xxx xxx xxxx</p>
                    <p>Email: chauhan.harishankar@gmail.com</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Map Section -->
    <section class="map-section" id="map">
        <div class="container">
            <div class="section-header">
                <h2>Our Location</h2>
                <p>Visit us at our conveniently located store in the Medical District</p>
            </div>
            
            <div class="map-container">
                <div class="map-placeholder">
                    <div>
                        <i class="fas fa-map-marked-alt fa-3x"></i>
                        <p>Interactive Map Location</p>
                        <p>GAIGHAT NEAR SHIV MANDIR</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Prescriptions Section -->
    <section class="prescriptions" id="prescriptions">
        <div class="container">
            <div class="section-header">
                <h2>Active Prescriptions</h2>
                <p>Manage and refill your current prescriptions</p>
            </div>
            
            <div class="prescription-grid">
                <div class="prescription-card">
                    <div class="prescription-header">
                        <h3>Atorvastatin</h3>
                        <span class="status active">Active</span>
                    </div>
                    <div class="prescription-details">
                        <div>
                            <strong>Prescribed By:</strong>
                            <p>Dr. manish sharna </p>
                        </div>
                        <div>
                            <strong>Dosage:</strong>
                            <p>20mg daily</p>
                        </div>
                        <div>
                            <strong>Start Date:</strong>
                            <p>May 15, 2023</p>
                        </div>
                        <div>
                            <strong>Refills Left:</strong>
                            <p>2</p>
                        </div>
                    </div>
                    <button class="btn">Request Refill</button>
                </div>
                
                <div class="prescription-card">
                    <div class="prescription-header">
                        <h3>Metformin</h3>
                        <span class="status refill">Refill Needed</span>
                    </div>
                    <div class="prescription-details">
                        <div>
                            <strong>Prescribed By:</strong>
                            <p>Dr. rahul singh</p>
                        </div>
                        <div>
                            <strong>Dosage:</strong>
                            <p>500mg twice daily</p>
                        </div>
                        <div>
                            <strong>Start Date:</strong>
                            <p>April 10, 2023</p>
                        </div>
                        <div>
                            <strong>Refills Left:</strong>
                            <p>0</p>
                        </div>
                    </div>
                    <button class="btn">Request Refill</button>
                </div>
                
                <div class="prescription-card">
                    <div class="prescription-header">
                        <h3>Lisinopril</h3>
                        <span class="status active">Active</span>
                    </div>
                    <div class="prescription-details">
                        <div>
                            <strong>Prescribed By:</strong>
                            <p>Dr. harishankar chauhan</p>
                        </div>
                        <div>
                            <strong>Dosage:</strong>
                            <p>10mg daily</p>
                        </div>
                        <div>
                            <strong>Start Date:</strong>
                            <p>June 2, 2023</p>
                        </div>
                        <div>
                            <strong>Refills Left:</strong>
                            <p>3</p>
                        </div>
                    </div>
                    <button class="btn">Request Refill</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Appointment Section -->
    <section class="appointment" id="appointment">
        <div class="container">
            <div class="section-header">
                <h2>Book an Appointment</h2>
                <p>Schedule a consultation with our pharmacists or book your health checkup online</p>
            </div>
            
            <div class="appointment-form">
                <form>
                    <div class="form-group">
                        <label for="name">Full Name</label>
                        <input type="text" id="name" placeholder="Enter your full name">
                    </div>
                    
                    <div class="form-group">
                        <label for="email">Email Address</label>
                        <input type="email" id="email" placeholder="Enter your email">
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Phone Number</label>
                        <input type="tel" id="phone" placeholder="Enter your phone number">
                    </div>
                    
                    <div class="form-group">
                        <label for="service">Service Required</label>
                        <select id="service">
                            <option value="">Select a service</option>
                            <option value="consultation">Pharmacist Consultation</option>
                            <option value="checkup">Health Checkup</option>
                            <option value="vaccination">Vaccination</option>
                            <option value="prescription">Prescription Refill</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="date">Preferred Date</label>
                        <input type="date" id="date">
                    </div>
                    
                    <div class="form-group">
                        <label for="message">Additional Information</label>
                        <textarea id="message" rows="4" placeholder="Any special requirements or notes"></textarea>
                    </div>
                    
                    <button type="submit" class="btn">Book Appointment</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h3>MediCare 3D</h3>
                    <p>Your trusted healthcare partner providing quality medicines and personalized care since 2005.</p>
                    <div class="social-links">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    </div>
                </div>
                
                <div class="footer-col">
                    <h3>Quick Links</h3>
                    <ul>
                        <li><a href="#home">Home</a></li>
                        <li><a href="#owner">About Owner</a></li>
                        <li><a href="#info">Store Information</a></li>
                        <li><a href="#appointment">Book Appointment</a></li>
                        <li><a href="#prescriptions">Active Prescriptions</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3>Our Services</h3>
                    <ul>
                        <li><a href="#">Prescription Medicines</a></li>
                        <li><a href="#">Health Checkups</a></li>
                        <li><a href="#">Vaccinations</a></li>
                        <li><a href="#">Medical Equipment</a></li>
                        <li><a href="#">Health Consultations</a></li>
                    </ul>
                </div>
                
                <div class="footer-col">
                    <h3>Contact Info</h3>
                    <ul>
                        <li><i class="fas fa-map-marker-alt"></i> Gaighat reoti ballia 277209</li>
                        <li><i class="fas fa-phone"></i>7720970826</li>
                        <li><i class="fas fa-envelope"></i>chauhan.harishankar@gmail.com</li>
                        <li><i class="fas fa-clock"></i> Mon-Fri: 8AM-9PM, Sat: 9AM-7PM</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>&copy; 2023 MediCare 3D. All Rights Reserved. Designed with <i class="fas fa-heart" style="color: var(--accent);"></i> for your health.</p>
            </div>
        </div>
    </footer>

    <script>
        // Simple 3D effect on scroll
        document.addEventListener('DOMContentLoaded', function() {
            // Parallax effect for hero section
            window.addEventListener('scroll', function() {
                const scrollPosition = window.scrollY;
                const hero = document.querySelector('.hero');
                hero.style.backgroundPositionY = -scrollPosition * 0.5 + 'px';
                
                // Rotate cards slightly on scroll
                const cards = document.querySelectorAll('.card');
                cards.forEach(card => {
                    const cardPosition = card.getBoundingClientRect().top;
                    const rotation = cardPosition * 0.02;
                    card.style.transform = `translateY(${Math.min(0, -scrollPosition * 0.2)}px) rotateY(${rotation}deg) translateZ(20px)`;
                });
                
                // Apply 3D effect to map
                const map = document.querySelector('.map-container');
                if(map) {
                    const mapPosition = map.getBoundingClientRect().top;
                    const mapRotation = mapPosition * 0.01;
                    map.style.transform = `rotateX(${5 - mapRotation}deg) translateZ(30px)`;
                }
            });
            
            // Form submission
            const form = document.querySelector('form');
            if(form) {
                form.addEventListener('submit', function(e) {
                    e.preventDefault();
                    alert('Thank you! Your appointment request has been submitted. We will contact you shortly to confirm.');
                    form.reset();
                });
            }
            
            // Prescription refill buttons
            const refillButtons = document.querySelectorAll('.prescription-card .btn');
            refillButtons.forEach(button => {
                button.addEventListener('click', function(e) {
                    e.preventDefault();
                    const medName = this.closest('.prescription-card').querySelector('h3').textContent;
                    alert(`Refill request submitted for ${medName}. We will notify you when it's ready for pickup.`);
                });
            });
            
            // Smooth scrolling for navigation
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    const target = document.querySelector(this.getAttribute('href'));
                    if(target) {
                        window.scrollTo({
                            top: target.offsetTop - 80,
                            behavior: 'smooth'
                        });
                    }
                });
            });
        });
    </script>
</body>
</html>
