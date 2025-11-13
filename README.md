<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PMT - Multi-Domaines d'Excellence</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Variables CSS pour les couleurs par domaine */
        :root {
            --pressing-color: #3498db;
            --services-color: #9b59b6;
            --agro-color: #27ae60;
            --elevage-color: #e67e22;
            --text-dark: #2c3e50;
            --text-light: #ecf0f1;
            --bg-light: #f9f9f9;
            --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        /* Reset et styles de base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            overflow-x: hidden;
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        @keyframes slideInLeft {
            from { transform: translateX(-100px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        @keyframes slideInRight {
            from { transform: translateX(100px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
            100% { transform: translateY(0px); }
        }

        /* Header et Navigation */
        header {
            background: linear-gradient(135deg, var(--pressing-color), var(--agro-color));
            color: var(--text-light);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            z-index: 1000;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .logo {
            display: flex;
            align-items: center;
            animation: slideInLeft 1s ease;
        }

        .logo img {
            height: 60px;
            margin-right: 15px;
            filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2));
        }

        .logo h1 {
            font-size: 1.8rem;
            font-weight: 700;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.3);
        }

        nav ul {
            display: flex;
            list-style: none;
            animation: slideInRight 1s ease;
        }

        nav ul li {
            margin-left: 2rem;
            position: relative;
        }

        nav ul li a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 600;
            padding: 0.5rem 0;
            transition: var(--transition);
            position: relative;
        }

        nav ul li a:hover {
            color: #fff;
        }

        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background-color: #fff;
            transition: var(--transition);
        }

        nav ul li a:hover::after {
            width: 100%;
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Section Hero */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1497366754035-f200968a6e72?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80') no-repeat center center/cover;
            color: var(--text-light);
            padding-top: 80px;
        }

        .hero-content {
            max-width: 800px;
            padding: 0 2rem;
            animation: fadeIn 1.5s ease;
        }

        .hero h2 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .hero p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, var(--pressing-color), var(--agro-color));
            color: white;
            padding: 1rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 1.2rem;
            transition: var(--transition);
            box-shadow: var(--shadow);
            animation: pulse 2s infinite;
        }

        .cta-button:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
            animation: none;
        }

        /* Sections de domaines */
        .domain-section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2.5rem;
            position: relative;
            padding-bottom: 1rem;
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 4px;
            background: linear-gradient(45deg, var(--pressing-color), var(--agro-color));
            border-radius: 2px;
        }

        .domain-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .domain-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(20px);
        }

        .domain-card.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .domain-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .domain-card.pressing {
            border-top: 5px solid var(--pressing-color);
        }

        .domain-card.services {
            border-top: 5px solid var(--services-color);
        }

        .domain-card.agro {
            border-top: 5px solid var(--agro-color);
        }

        .domain-card.elevage {
            border-top: 5px solid var(--elevage-color);
        }

        .card-image {
            height: 200px;
            overflow: hidden;
            position: relative;
        }

        .card-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: var(--transition);
        }

        .domain-card:hover .card-image img {
            transform: scale(1.1);
        }

        .card-content {
            padding: 1.5rem;
        }

        .card-content h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }

        .card-content p {
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .card-button {
            display: inline-block;
            padding: 0.7rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
        }

        .pressing .card-button {
            background-color: var(--pressing-color);
            color: white;
        }

        .services .card-button {
            background-color: var(--services-color);
            color: white;
        }

        .agro .card-button {
            background-color: var(--agro-color);
            color: white;
        }

        .elevage .card-button {
            background-color: var(--elevage-color);
            color: white;
        }

        .card-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        /* Pages spécialisées */
        .domain-page {
            display: none;
            padding-top: 100px;
            min-height: 100vh;
        }

        .domain-page.active {
            display: block;
        }

        .page-hero {
            height: 60vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--text-light);
            padding: 2rem;
            margin-bottom: 3rem;
        }

        .pressing-hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1582735689256-69e5f96c5faa?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80') no-repeat center center/cover;
        }

        .services-hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80') no-repeat center center/cover;
        }

        .agro-hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1500382017468-9049fed747ef?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80') no-repeat center center/cover;
        }

        .elevage-hero {
            background: linear-gradient(rgba(0, 0, 0, 0.6), rgba(0, 0, 0, 0.6)), url('https://images.unsplash.com/photo-1596704135020-6bde3e7c7c3d?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80') no-repeat center center/cover;
        }

        .page-hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }

        .page-hero p {
            font-size: 1.5rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .page-content {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem 5rem;
        }

        .service-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-bottom: 4rem;
        }

        .service-item {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
            transition: var(--transition);
            text-align: center;
            opacity: 0;
            transform: translateY(20px);
        }

        .service-item.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .service-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        .service-item i {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .pressing-page .service-item i {
            color: var(--pressing-color);
        }

        .services-page .service-item i {
            color: var(--services-color);
        }

        .agro-page .service-item i {
            color: var(--agro-color);
        }

        .elevage-page .service-item i {
            color: var(--elevage-color);
        }

        .service-item h4 {
            font-size: 1.3rem;
            margin-bottom: 1rem;
        }

        .page-testimonials {
            background-color: #f9f9f9;
            padding: 4rem 2rem;
            border-radius: 10px;
            margin-top: 3rem;
        }

        .testimonial-cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .testimonial-card {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: var(--shadow);
            transition: var(--transition);
            opacity: 0;
            transform: translateY(20px);
        }

        .testimonial-card.visible {
            opacity: 1;
            transform: translateY(0);
        }

        .testimonial-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        .testimonial-text {
            font-style: italic;
            margin-bottom: 1.5rem;
            position: relative;
        }

        .testimonial-text::before {
            content: '"';
            font-size: 4rem;
            position: absolute;
            top: -1rem;
            left: -1rem;
            opacity: 0.3;
        }

        .pressing-page .testimonial-text::before {
            color: var(--pressing-color);
        }

        .services-page .testimonial-text::before {
            color: var(--services-color);
        }

        .agro-page .testimonial-text::before {
            color: var(--agro-color);
        }

        .elevage-page .testimonial-text::before {
            color: var(--elevage-color);
        }

        .testimonial-author {
            display: flex;
            align-items: center;
        }

        .testimonial-author img {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            margin-right: 1rem;
            object-fit: cover;
        }

        .back-button {
            display: inline-block;
            background: var(--text-dark);
            color: white;
            padding: 0.8rem 1.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
            margin-bottom: 2rem;
        }

        .back-button:hover {
            background: #1a252f;
            transform: translateY(-3px);
        }

        /* Section Contact */
        .contact-section {
            padding: 5rem 2rem;
            background: linear-gradient(135deg, var(--services-color), var(--elevage-color));
            color: var(--text-light);
        }

        .contact-container {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
        }

        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 1.5rem;
        }

        .contact-info p {
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
        }

        .contact-info i {
            margin-right: 1rem;
            font-size: 1.2rem;
            width: 20px;
        }

        .contact-form {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: 10px;
            backdrop-filter: blur(10px);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.8rem;
            border: none;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.9);
        }

        .form-group textarea {
            height: 150px;
            resize: vertical;
        }

        .submit-btn {
            background: var(--pressing-color);
            color: white;
            border: none;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 600;
            cursor: pointer;
            transition: var(--transition);
        }

        .submit-btn:hover {
            background: #2980b9;
            transform: translateY(-3px);
        }

        /* Footer */
        footer {
            background-color: var(--text-dark);
            color: var(--text-light);
            padding: 3rem 2rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
        }

        .footer-column h3 {
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
            position: relative;
            padding-bottom: 0.5rem;
        }

        .footer-column h3::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 2px;
            background-color: var(--pressing-color);
        }

        .footer-column p, .footer-column a {
            margin-bottom: 1rem;
            display: block;
            color: #bdc3c7;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-column a:hover {
            color: white;
            padding-left: 5px;
        }

        .social-icons {
            display: flex;
            gap: 1rem;
            margin-top: 1rem;
        }

        .social-icons a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: rgba(255, 255, 255, 0.1);
            transition: var(--transition);
        }

        .social-icons a:hover {
            background-color: var(--pressing-color);
            transform: translateY(-5px);
        }

        .copyright {
            text-align: center;
            margin-top: 3rem;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .header-container {
                padding: 0 1rem;
            }

            nav ul {
                display: none;
                position: absolute;
                top: 100%;
                left: 0;
                width: 100%;
                background-color: rgba(0, 0, 0, 0.9);
                flex-direction: column;
                padding: 1rem 0;
            }

            nav ul.active {
                display: flex;
            }

            nav ul li {
                margin: 0;
                text-align: center;
                padding: 0.7rem 0;
            }

            .mobile-menu {
                display: block;
            }

            .hero h2 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.2rem;
            }

            .domain-section {
                padding: 3rem 1rem;
            }

            .page-hero h1 {
                font-size: 2.5rem;
            }

            .page-hero p {
                font-size: 1.2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="header-container">
            <div class="logo">
                <!-- Remplacez par votre logo -->
                <img src="logo.png" alt="Logo PMT">
                <h1>PMT Multi-Domaines</h1>
            </div>
            <nav>
                <div class="mobile-menu">
                    <i class="fas fa-bars"></i>
                </div>
                <ul>
                    <li><a href="#" class="nav-link" data-page="accueil">Accueil</a></li>
                    <li><a href="#" class="nav-link" data-page="pressing">Pressing</a></li>
                    <li><a href="#" class="nav-link" data-page="services">Services</a></li>
                    <li><a href="#" class="nav-link" data-page="agro">Agro-Pastoral</a></li>
                    <li><a href="#" class="nav-link" data-page="elevage">Élevage</a></li>
                    <li><a href="#" class="nav-link" data-page="contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Page d'Accueil -->
    <section id="accueil" class="domain-page active">
        <!-- Section Hero -->
        <section class="hero">
            <div class="hero-content">
                <h2>PMT - Excellence dans tous les domaines</h2>
                <p>Découvrez nos services de pressing, prestations de services et activités agro-pastorales</p>
                <a href="#domaines" class="cta-button">Découvrir nos domaines</a>
            </div>
        </section>

        <!-- Section Domaines -->
        <section class="domain-section" id="domaines">
            <h2 class="section-title">Nos Domaines d'Activité</h2>
            <div class="domain-cards">
                <!-- Carte Pressing -->
                <div class="domain-card pressing">
                    <div class="card-image">
                        <img src="https://images.unsplash.com/photo-1582735689256-69e5f96c5faa?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Pressing professionnel">
                    </div>
                    <div class="card-content">
                        <h3>Pressing</h3>
                        <p>Service de nettoyage à sec et aqua-lavage de qualité supérieure pour tous vos vêtements. Nous offrons le ramassage et la livraison à domicile avec efficacité et rapidité.</p>
                        <a href="#" class="card-button nav-link" data-page="pressing">En savoir plus</a>
                    </div>
                </div>

                <!-- Carte Prestations de Services -->
                <div class="domain-card services">
                    <div class="card-image">
                        <img src="https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Services professionnels">
                    </div>
                    <div class="card-content">
                        <h3>Prestations de Services</h3>
                        <p>Une gamme complète de services professionnels pour les particuliers et les entreprises. De la maintenance à la consultation, nous avons la solution adaptée à vos besoins.</p>
                        <a href="#" class="card-button nav-link" data-page="services">En savoir plus</a>
                    </div>
                </div>

                <!-- Carte Agro-Pastoral -->
                <div class="domain-card agro">
                    <div class="card-image">
                        <img src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Agriculture camerounaise">
                    </div>
                    <div class="card-content">
                        <h3>Agro-Pastoral</h3>
                        <p>Agriculture durable et élevage responsable. Nous cultivons des produits de qualité tout en respectant l'environnement et en préservant les ressources naturelles.</p>
                        <a href="#" class="card-button nav-link" data-page="agro">En savoir plus</a>
                    </div>
                </div>

                <!-- Carte Élevage de Poulets -->
                <div class="domain-card elevage">
                    <div class="card-image">
                        <img src="https://images.unsplash.com/photo-1596704135020-6bde3e7c7c3d?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" alt="Élevage de poulets">
                    </div>
                    <div class="card-content">
                        <h3>Élevage de Poulets</h3>
                        <p>Élevage de volailles de qualité dans des conditions optimales. Nous garantissons des produits sains et savoureux grâce à nos méthodes d'élevage respectueuses.</p>
                        <a href="#" class="card-button nav-link" data-page="elevage">En savoir plus</a>
                    </div>
                </div>
            </div>
        </section>
    </section>

    <!-- Page Pressing -->
    <section id="pressing" class="domain-page pressing-page">
        <div class="page-hero pressing-hero">
            <div>
                <h1>PMT Pressing</h1>
                <p>Service professionnel de nettoyage et d'entretien de vos vêtements</p>
            </div>
        </div>

        <div class="page-content">
            <a href="#" class="back-button nav-link" data-page="accueil"><i class="fas fa-arrow-left"></i> Retour à l'accueil</a>

            <h2 class="section-title">Nos Services de Pressing</h2>
            
            <div class="service-grid">
                <div class="service-item">
                    <i class="fas fa-tshirt"></i>
                    <h4>Nettoyage à Sec</h4>
                    <p>Technique de nettoyage professionnel pour les tissus délicats qui ne supportent pas l'eau. Idéal pour vos costumes, manteaux et vêtements de cérémonie.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-tint"></i>
                    <h4>Aqua-Lavage</h4>
                    <p>Lavage à l'eau avec des produits spécifiques pour un nettoyage en profondeur et respectueux de vos vêtements du quotidien.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-truck"></i>
                    <h4>Ramassage & Livraison</h4>
                    <p>Service de ramassage et de livraison à domicile pour votre commodité. Appelez-nous et nous venons à vous!</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-bolt"></i>
                    <h4>Service Rapide</h4>
                    <p>Efficacité et rapidité garanties pour répondre à vos besoins urgents. Service express disponible.</p>
                </div>
            </div>

            <div class="page-testimonials">
                <h2 class="section-title">Témoignages de nos Clients</h2>
                <div class="testimonial-cards">
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Service de pressing exceptionnel ! Mes vêtements sont toujours parfaitement nettoyés et repassés. Le service de livraison à domicile est un vrai plus pour moi qui travaille toute la journée.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/44.jpg" alt="Client">
                            <div>
                                <h4>Adèle M.</h4>
                                <p>Yaoundé</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Je confie tous mes costumes à PMT Pressing depuis 2 ans. Le résultat est toujours impeccable et le service rapide. Je recommande vivement!
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/32.jpg" alt="Client">
                            <div>
                                <h4>Jean-Baptiste N.</h4>
                                <p>Douala</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            En tant qu'hôtelier, je fais confiance à PMT Pressing pour le linge de mon établissement. Service professionnel et fiable.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/67.jpg" alt="Client">
                            <div>
                                <h4>Samuel T.</h4>
                                <p>Bafoussam</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <div style="text-align: center; margin-top: 3rem;">
                <h3>Contactez notre Agence d'Anguissa</h3>
                <p><strong>Téléphone:</strong> 699 51 06 50 / 676 85 41 52</p>
                <p><strong>Horaires:</strong> Lundi - Samedi: 7h30 - 19h00</p>
            </div>
        </div>
    </section>

    <!-- Page Prestations de Services -->
    <section id="services" class="domain-page services-page">
        <div class="page-hero services-hero">
            <div>
                <h1>Prestations de Services</h1>
                <p>Solutions professionnelles adaptées à vos besoins</p>
            </div>
        </div>

        <div class="page-content">
            <a href="#" class="back-button nav-link" data-page="accueil"><i class="fas fa-arrow-left"></i> Retour à l'accueil</a>

            <h2 class="section-title">Nos Services Professionnels</h2>
            
            <div class="service-grid">
                <div class="service-item">
                    <i class="fas fa-tools"></i>
                    <h4>Maintenance Technique</h4>
                    <p>Services de maintenance pour particuliers et entreprises, interventions rapides et efficaces pour tous types de problèmes techniques.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-laptop-house"></i>
                    <h4>Services à Domicile</h4>
                    <p>Assistance et services divers à domicile pour faciliter votre quotidien. De la petite réparation à l'installation complète.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-handshake"></i>
                    <h4>Conseil & Consulting</h4>
                    <p>Accompagnement personnalisé pour optimiser vos projets et activités. Expertise professionnelle à votre service.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-headset"></i>
                    <h4>Assistance Technique</h4>
                    <p>Support et assistance technique pour résoudre vos problèmes rapidement. Disponible par téléphone et sur site.</p>
                </div>
            </div>

            <div class="page-testimonials">
                <h2 class="section-title">Témoignages de nos Clients</h2>
                <div class="testimonial-cards">
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            L'équipe de prestations de services a résolu mon problème de plomberie en un temps record. Professionnels et efficaces, je les recommande vivement.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/68.jpg" alt="Client">
                            <div>
                                <h4>Martine F.</h4>
                                <p>Yaoundé</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Service de consulting de qualité qui nous a aidés à optimiser notre processus de production. Résultats concrets et mesurables.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/54.jpg" alt="Client">
                            <div>
                                <h4>Alain K.</h4>
                                <p>Douala</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Intervention rapide et professionnelle pour l'installation de notre système de sécurité. Je suis entièrement satisfait du service.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/76.jpg" alt="Client">
                            <div>
                                <h4>Patrice D.</h4>
                                <p>Bafoussam</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Page Agro-Pastoral -->
    <section id="agro" class="domain-page agro-page">
        <div class="page-hero agro-hero">
            <div>
                <h1>Agro-Pastoral</h1>
                <p>Agriculture durable et élevage responsable</p>
            </div>
        </div>

        <div class="page-content">
            <a href="#" class="back-button nav-link" data-page="accueil"><i class="fas fa-arrow-left"></i> Retour à l'accueil</a>

            <h2 class="section-title">Nos Cultures Locales</h2>
            
            <div class="service-grid">
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1627485937980-83c1cd4b1d1d?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Maïs" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Maïs</h4>
                    <p>Culture de maïs local de qualité, base de l'alimentation camerounaise. Production respectueuse de l'environnement et des traditions.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1571575173700-afb9492e6a50?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Pastèque" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Pastèque</h4>
                    <p>Production de pastèques juteuses et sucrées, cultivées avec soin pour garantir leur qualité et leur saveur unique.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1615485500707-84da80f5d159?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Poivre" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Poivre</h4>
                    <p>Cultivé selon des méthodes traditionnelles, notre poivre apporte une saveur authentique à vos plats.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1594282487580-8c0f5da3b499?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Légumes Djamche" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Légumes Djapche</h4>
                    <p>Légumes traditionnels bamouns, riches en nutriments et cultivés dans le respect des techniques ancestrales.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1594282487580-8c0f5da3b499?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Gombo" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Gombo</h4>
                    <p>Légume local très prisé, le gombo est cultivé avec soin pour préserver ses qualités nutritionnelles et son goût unique.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1570196917327-8a71a6f8d0b7?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Piment" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Piment</h4>
                    <p>Piments locaux cultivés selon des méthodes traditionnelles, parfaits pour relever vos plats camerounais.</p>
                </div>
                <div class="service-item">
                    <img src="concombre.jpg" alt="Concombre" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Concombre</h4>
                    <p>Production de concombres frais et croquants, parfaits pour les salades et plats camerounais traditionnels.</p>
                </div>
            </div>

            <div class="page-testimonials">
                <h2 class="section-title">Témoignages de nos Clients</h2>
                <div class="testimonial-cards">
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Les légumes de PMT sont d'une fraîcheur exceptionnelle. Le gombo et le djamche ont un goût authentique qu'on ne trouve nulle part ailleurs.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/23.jpg" alt="Client">
                            <div>
                                <h4>Béatrice N.</h4>
                                <p>Bafoussam</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Je me fournis en maïs chez PMT depuis des années. La qualité est constante et le prix raisonnable. Vraiment satisfait.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/45.jpg" alt="Client">
                            <div>
                                <h4>Roger T.</h4>
                                <p>Yaoundé</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Le piment de PMT est exceptionnel! Il relève parfaitement mes plats sans être trop fort. Je ne peux plus m'en passer.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/57.jpg" alt="Client">
                            <div>
                                <h4>Chantal M.</h4>
                                <p>Douala</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Page Élevage -->
    <section id="elevage" class="domain-page elevage-page">
        <div class="page-hero elevage-hero">
            <div>
                <h1>Élevage de Poulets</h1>
                <p>Volailles de qualité élevées dans des conditions optimales</p>
            </div>
        </div>

        <div class="page-content">
            <a href="#" class="back-button nav-link" data-page="accueil"><i class="fas fa-arrow-left"></i> Retour à l'accueil</a>

            <h2 class="section-title">Notre Élevage</h2>
            
            <div class="service-grid">
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1596704135020-6bde3e7c7c3d?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Poulets de chair" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Poulets de Chair</h4>
                    <p>Production de poulets de qualité élevés dans des conditions optimales. Alimentation saine et soins vétérinaires réguliers.</p>
                </div>
                <div class="service-item">
                    <img src="https://images.unsplash.com/photo-1588117305386-c52a7f8b460e?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80" alt="Poules pondeuses" style="width: 100%; height: 150px; object-fit: cover; border-radius: 8px;">
                    <h4>Poules Ponteuses</h4>
                    <p>Élevage de poules pour la production d'œufs frais de qualité supérieure. Des œufs riches en nutriments et savoureux.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-shield-alt"></i>
                    <h4>Santé Animale</h4>
                    <p>Suivi vétérinaire rigoureux pour garantir la santé et le bien-être des volailles. Conditions d'élevage respectueuses.</p>
                </div>
                <div class="service-item">
                    <i class="fas fa-truck"></i>
                    <h4>Livraison Directe</h4>
                    <p>Service de livraison de produits frais directement chez vous ou sur les marchés. Fraîcheur garantie.</p>
                </div>
            </div>

            <div class="page-testimonials">
                <h2 class="section-title">Témoignages de nos Clients</h2>
                <div class="testimonial-cards">
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Les poulets de PMT sont d'une qualité remarquable. Tendres et savoureux, c'est devenu notre fournisseur exclusif pour toute la famille.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/54.jpg" alt="Client">
                            <div>
                                <h4>Paul D.</h4>
                                <p>Yaoundé</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            En tant que restaurateur, la qualité des produits est primordiale. Les poulets PMT répondent parfaitement à mes exigences.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/men/33.jpg" alt="Client">
                            <div>
                                <h4>André N.</h4>
                                <p>Douala</p>
                            </div>
                        </div>
                    </div>
                    <div class="testimonial-card">
                        <div class="testimonial-text">
                            Les œufs de PMT sont toujours frais et de bon calibre. Je les recommande à tous mes amis et voisins.
                        </div>
                        <div class="testimonial-author">
                            <img src="https://randomuser.me/api/portraits/women/41.jpg" alt="Client">
                            <div>
                                <h4>Marie-Louise K.</h4>
                                <p>Bafoussam</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Page Contact -->
    <section id="contact" class="domain-page">
        <section class="contact-section">
            <div class="contact-container">
                <div class="contact-info">
                    <h3>Contactez-Nous</h3>
                    <p><i class="fas fa-map-marker-alt"></i> Agence d'Anguissa, Yaoundé, Cameroun</p>
                    <p><i class="fas fa-phone"></i> 699 51 06 50 / 676 85 41 52</p>
                    <p><i class="fas fa-envelope"></i> contact@pmt-domaines.com</p>
                    <p><i class="fas fa-clock"></i> Lun - Sam: 8h00 - 18h00</p>
                    
                    <div class="social-icons">
                        <a href="#"><i class="fab fa-facebook-f"></i></a>
                        <a href="#"><i class="fab fa-whatsapp"></i></a>
                        <a href="#"><i class="fab fa-instagram"></i></a>
                        <a href="#"><i class="fab fa-twitter"></i></a>
                    </div>
                </div>
                
                <div class="contact-form">
                    <h3>Envoyez-nous un message</h3>
                    <form id="contactForm">
                        <div class="form-group">
                            <label for="name">Nom complet</label>
                            <input type="text" id="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Téléphone</label>
                            <input type="tel" id="phone">
                        </div>
                        <div class="form-group">
                            <label for="service">Service concerné</label>
                            <select id="service">
                                <option value="pressing">Pressing</option>
                                <option value="services">Prestations de Services</option>
                                <option value="agro">Agro-Pastoral</option>
                                <option value="elevage">Élevage de Poulets</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" required></textarea>
                        </div>
                        <button type="submit" class="submit-btn">Envoyer le message</button>
                    </form>
                </div>
            </div>
        </section>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-column">
                <h3>PMT Multi-Domaines</h3>
                <p>Excellence et innovation dans tous nos domaines d'activité. Nous nous engageons à fournir des services de qualité supérieure.</p>
                <div class="social-icons">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-linkedin-in"></i></a>
                </div>
            </div>
            <div class="footer-column">
                <h3>Nos Domaines</h3>
                <a href="#" class="nav-link" data-page="pressing">Pressing</a>
                <a href="#" class="nav-link" data-page="services">Prestations de Services</a>
                <a href="#" class="nav-link" data-page="agro">Agro-Pastoral</a>
                <a href="#" class="nav-link" data-page="elevage">Élevage de Poulets</a>
            </div>
            <div class="footer-column">
                <h3>Liens Rapides</h3>
                <a href="#" class="nav-link" data-page="accueil">Accueil</a>
                <a href="#" class="nav-link" data-page="contact">Contact</a>
            </div>
        </div>
        <div class="copyright">
            <p>&copy; 2023 PMT Multi-Domaines. Tous droits réservés.</p>
        </div>
    </footer>

    <script>
        // Navigation entre les pages
        document.addEventListener('DOMContentLoaded', function() {
            // Menu mobile
            const mobileMenu = document.querySelector('.mobile-menu');
            const navMenu = document.querySelector('nav ul');
            
            mobileMenu.addEventListener('click', function() {
                navMenu.classList.toggle('active');
            });

            // Navigation entre les pages
            const navLinks = document.querySelectorAll('.nav-link');
            const pages = document.querySelectorAll('.domain-page');
            
            navLinks.forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetPage = this.getAttribute('data-page');
                    
                    // Masquer toutes les pages
                    pages.forEach(page => {
                        page.classList.remove('active');
                    });
                    
                    // Afficher la page cible
                    document.getElementById(targetPage).classList.add('active');
                    
                    // Fermer le menu mobile si ouvert
                    navMenu.classList.remove('active');
                    
                    // Remonter en haut de la page
                    window.scrollTo(0, 0);
                });
            });

            // Animation des éléments au défilement
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                    }
                });
            }, { threshold: 0.1 });
            
            // Observer les cartes de domaine
            const domainCards = document.querySelectorAll('.domain-card');
            domainCards.forEach(card => {
                observer.observe(card);
            });
            
            // Observer les éléments de service
            const serviceItems = document.querySelectorAll('.service-item');
            serviceItems.forEach(item => {
                observer.observe(item);
            });
            
            // Observer les témoignages
            const testimonialCards = document.querySelectorAll('.testimonial-card');
            testimonialCards.forEach(card => {
                observer.observe(card);
            });

            // Animation du header au défilement
            const header = document.querySelector('header');
            
            window.addEventListener('scroll', function() {
                if (window.scrollY > 100) {
                    header.style.padding = '0.5rem 0';
                    header.style.boxShadow = '0 4px 10px rgba(0, 0, 0, 0.2)';
                } else {
                    header.style.padding = '1rem 0';
                    header.style.boxShadow = '0 4px 6px rgba(0, 0, 0, 0.1)';
                }
            });

            // Formulaire de contact
            const contactForm = document.getElementById('contactForm');
            if (contactForm) {
                contactForm.addEventListener('submit', function(e) {
                    e.preventDefault();
                    alert('Merci pour votre message ! Nous vous contacterons bientôt.');
                    contactForm.reset();
                });
            }
        });
    </script>
</body>
</html>
