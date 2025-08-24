<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Conexiones Reales | El Evento para Solteros</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* --- Paleta de Colores y Variables --- */
        :root {
            --primary-color: #E63946; /* Rojo vibrante */
            --secondary-color: #457B9D; /* Azul sereno */
            --dark-color: #1D3557; /* Azul oscuro para texto */
            --light-color: #F1FAEE; /* Crema claro para fondos */
            --white-color: #FFFFFF;
        }

        /* --- Estilos Generales --- */
        body {
            font-family: 'Poppins', sans-serif;
            margin: 0;
            padding: 0;
            background-color: var(--light-color);
            color: var(--dark-color);
            line-height: 1.7;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            overflow: hidden;
            padding: 0 2rem;
        }

        section {
            padding: 4rem 0;
        }

        h1, h2, h3 {
            font-weight: 700;
        }

        h2 {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 3rem;
        }
        
        h2 .highlight {
            color: var(--primary-color);
        }

        .cta-button {
            display: inline-block;
            background-color: var(--primary-color);
            color: var(--white-color);
            padding: 15px 35px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            border-radius: 50px;
            box-shadow: 0 5px 15px rgba(230, 57, 70, 0.4);
            transition: all 0.3s ease;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(230, 57, 70, 0.6);
        }

        /* --- Cabecera (Hero Section) --- */
        .hero {
            background: linear-gradient(rgba(29, 53, 87, 0.7), rgba(29, 53, 87, 0.7)), url(https://images.unsplash.com/photo-1519671482739-967b7b21cd5e?ixlib=rb-4.0.3&q=85&fm=jpg&crop=entropy&cs=srgb&w=3600) no-repeat center center/cover;
            color: var(--white-color);
            height: 90vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 1rem;
        }
        
        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
        }

        .hero-content p {
            font-size: 1.3rem;
            margin-bottom: 2.5rem;
            max-width: 700px;
        }

        /* --- Sección "¿Por qué nosotros?" --- */
        .why-us {
            background: var(--white-color);
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            text-align: center;
        }

        .feature-item svg {
            width: 60px;
            height: 60px;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .feature-item h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        /* --- Sección de Detalles --- */
        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }
        
        .detail-card {
            background: var(--white-color);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 25px rgba(0,0,0,0.08);
        }

        .detail-card strong {
            font-size: 1.5rem;
            color: var(--secondary-color);
            display: block;
            margin-bottom: 0.5rem;
        }
        
        .price-highlight {
            font-weight: 700;
            color: var(--dark-color);
        }

        /* --- Sección de Testimonios --- */
        .testimonials {
            background: var(--secondary-color);
            color: var(--white-color);
        }
        
        .testimonials h2 {
            color: var(--white-color);
        }
        
        .testimonial-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: 10px;
            margin-bottom: 1rem;
        }
        
        .testimonial-card p {
            font-style: italic;
            margin-bottom: 1rem;
        }
        
        .testimonial-card .author {
            font-weight: 700;
            text-align: right;
        }
        
        /* --- Sección CTA Final --- */
        .final-cta {
            text-align: center;
        }
        
        .final-cta p {
            max-width: 600px;
            margin: 0 auto 2rem auto;
            font-size: 1.1rem;
        }

        /* --- Footer --- */
        .footer {
            background: var(--dark-color);
            color: var(--light-color);
            text-align: center;
            padding: 2rem 1rem;
        }
        
        .footer p {
            margin: 0;
        }
        
        .footer a {
            color: var(--white-color);
            text-decoration: none;
            font-weight: 600;
        }

        /* --- Responsividad --- */
        @media (max-width: 768px) {
            h1 { font-size: 2.8rem !important; }
            h2 { font-size: 2rem; }
            .hero { height: 70vh; }
        }

    </style>
</head>
<body>

    <header class="hero">
        <div class="hero-content">
            <h1>Desliza a la derecha en la vida real.</h1>
            <p>Olvídate del chat interminable y las fotos de perfil engañosas. Es hora de sentir la chispa de una conexión auténtica, cara a cara.</p>
            <a href="#final-cta" class="cta-button">¡Reserva Tu Plaza!</a>
        </div>
    </header>

    <main>
        <section class="why-us">
            <div class="container">
                <h2>Cansado de lo <span class="highlight">mismo de siempre?</span></h2>
                <div class="features-grid">
                    <div class="feature-item">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126zM12 15.75h.007v.008H12v-.008z" /></svg>
                        <h3>Cero Perfiles Falsos</h3>
                        <p>Aquí solo hay gente real con ganas de socializar en un ambiente seguro y respetuoso.</p>
                    </div>
                    <div class="feature-item">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M8.625 12a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H8.25m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0H12m4.125 0a.375.375 0 11-.75 0 .375.375 0 01.75 0zm0 0h-.375M21 12c0 4.556-4.03 8.25-9 8.25a9.764 9.764 0 01-2.555-.337A5.972 5.972 0 015.41 20.97a5.969 5.969 0 01-.474-.065 4.48 4.48 0 00.978-2.025c.09-.457-.133-.901-.467-1.226C3.93 16.178 3 14.189 3 12c0-4.556 4.03-8.25 9-8.25s9 3.694 9 8.25z" /></svg>
                        <h3>Conversaciones Reales</h3>
                        <p>Deja atrás el "hola, qué tal" por chat. Disfruta de una charla fluida y natural desde el primer minuto.</p>
                    </div>
                    <div class="feature-item">
                        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M15.042 21.672L13.684 16.6m0 0l-2.51 2.225.569-9.47 5.227 7.917-3.286-.672zm-7.518-.267A8.25 8.25 0 1120.25 10.5M8.288 14.212A5.25 5.25 0 1117.25 10.5" /></svg>
                        <h3>Oportunidades Genuinas</h3>
                        <p>Creamos el ambiente perfecto y relajado para que la química surja sin presión y de forma orgánica.</p>
                    </div>
                </div>
            </div>
        </section>

        <section class="details">
            <div class="container">
                <h2>Tu Noche <span class="highlight">Perfecta</span></h2>
                <div class="details-grid">
                    <div class="detail-card">
                        <strong>📅 ¿Cuándo?</strong>
                        <p>Todos los sábados. El mejor plan para empezar el fin de semana conociendo gente nueva.</p>
                    </div>
                    <div class="detail-card">
                        <strong>📍 ¿Dónde?</strong>
                        <p>En un restaurante céntrico con ambiente privado para el grupo. Confirmamos la ubicación al reservar.</p>
                    </div>
                    <div class="detail-card">
                        <strong>🥂 ¿Qué incluye?</strong>
                        <p>Acceso al evento, dinámicas para romper el hielo y la oportunidad de conocer a todos los solteros.</p>
                    </div>
                    <div class="detail-card">
                        <strong>💶 La Inversión</strong>
                        <p>Invierte <span class="price-highlight">10€</span> en la posibilidad de conocer a alguien increíble. Menos que una cena aburrida, y mil veces más emocionante.</p>
                    </div>
                </div>
            </div>
        </section>
        
        <section class="testimonials">
            <div class="container">
                <h2>Lo que <span class="highlight">dicen</span> nuestros asistentes</h2>
                <div class="testimonial-card">
                    <p>"Dudé en venir, pero fue la mejor decisión. El ambiente es súper agradable y la gente muy abierta. ¡Me lo pasé genial y conocí a una persona muy especial!"</p>
                    <div class="author">- Ana R.</div>
                </div>
                <div class="testimonial-card">
                    <p>"Si buscas algo diferente a las apps, este es el sitio. Cero presión, buena conversación y la organización es de 10. ¡Repetiré sin duda!"</p>
                    <div class="author">- Carlos G.</div>
                </div>
            </div>
        </section>
        
        <section id="final-cta" class="final-cta">
            <div class="container">
                <h2>Tu próxima gran historia <span class="highlight">te está esperando.</span></h2>
                <p>Las plazas son limitadas para garantizar una experiencia de calidad. No dejes que la oportunidad pase de largo. Reserva tu sitio y atrévete a vivir una noche diferente.</p>
                <a href="mailto:eventosparaconocergente@email.com?subject=Reserva%20para%20el%20Evento%20de%20Solteros" class="cta-button">¡QUIERO MI ENTRADA!</a>
            </div>
        </section>
    </main>

    <footer class="footer">
        <div class="container">
            <p>Para más información, contáctanos en: <a href="mailto:eventosparaconocergente@email.com">eventosparaconocergente@email.com</a></p>
        </div>
    </footer>

</body>
</html>
