Welcome to the Amor.githud.io wiki!
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Página GitHub</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #0d1117;
            color: #c9d1d9;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header y Navegación */
        header {
            background-color: #161b22;
            padding: 20px 0;
            border-bottom: 1px solid #30363d;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .logo i {
            color: #58a6ff;
            font-size: 28px;
        }
        
        .logo h1 {
            font-size: 24px;
            color: #f0f6fc;
        }
        
        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }
        
        nav a {
            color: #c9d1d9;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }
        
        nav a:hover {
            color: #58a6ff;
        }
        
        /* Sección principal */
        .hero {
            padding: 80px 0;
            text-align: center;
            border-bottom: 1px solid #30363d;
        }
        
        .profile-img {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid #30363d;
            margin-bottom: 25px;
        }
        
        .hero h2 {
            font-size: 36px;
            margin-bottom: 15px;
            color: #f0f6fc;
        }
        
        .hero p {
            font-size: 20px;
            color: #8b949e;
            max-width: 700px;
            margin: 0 auto 25px;
        }
        
        .social-links {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }
        
        .social-links a {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            background-color: #21262d;
            border-radius: 50%;
            color: #c9d1d9;
            font-size: 22px;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background-color: #58a6ff;
            color: #0d1117;
            transform: translateY(-5px);
        }
        
        /* Sección de proyectos */
        .projects {
            padding: 80px 0;
        }
        
        .section-title {
            font-size: 32px;
            text-align: center;
            margin-bottom: 50px;
            color: #f0f6fc;
        }
        
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
        }
        
        .project-card {
            background-color: #161b22;
            border-radius: 10px;
            padding: 25px;
            border: 1px solid #30363d;
            transition: transform 0.3s, border-color 0.3s;
        }
        
        .project-card:hover {
            transform: translateY(-10px);
            border-color: #58a6ff;
        }
        
        .project-card h3 {
            font-size: 22px;
            margin-bottom: 15px;
            color: #58a6ff;
        }
        
        .project-card p {
            color: #8b949e;
            margin-bottom: 20px;
        }
        
        .tech-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 20px;
        }
        
        .tech {
            background-color: #21262d;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 14px;
            color: #c9d1d9;
        }
        
        .project-links {
            display: flex;
            gap: 15px;
        }
        
        .project-links a {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 8px 16px;
            background-color: #21262d;
            color: #c9d1d9;
            text-decoration: none;
            border-radius: 6px;
            transition: background-color 0.3s;
        }
        
        .project-links a:hover {
            background-color: #30363d;
        }
        
        /* Sección de habilidades */
        .skills {
            padding: 80px 0;
            background-color: #161b22;
            border-top: 1px solid #30363d;
            border-bottom: 1px solid #30363d;
        }
        
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 30px;
        }
        
        .skill-category h3 {
            font-size: 22px;
            margin-bottom: 20px;
            color: #f0f6fc;
        }
        
        .skill-list {
            list-style: none;
        }
        
        .skill-list li {
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .skill-list i {
            color: #58a6ff;
        }
        
        /* Footer */
        footer {
            padding: 40px 0;
            text-align: center;
        }
        
        .contact-info {
            margin-bottom: 30px;
        }
        
        .contact-info h3 {
            font-size: 22px;
            margin-bottom: 20px;
            color: #f0f6fc;
        }
        
        .contact-links {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .contact-links a {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: #58a6ff;
            text-decoration: none;
        }
        
        .copyright {
            color: #8b949e;
            font-size: 14px;
            border-top: 1px solid #30363d;
            padding-top: 20px;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                gap: 20px;
            }
            
            nav ul {
                gap: 15px;
            }
            
            .hero h2 {
                font-size: 28px;
            }
            
            .hero p {
                font-size: 18px;
            }
            
            .projects-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Header y Navegación -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <i class="fab fa-github"></i>
                <h1>DevProfile</h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">Inicio</a></li>
                    <li><a href="#projects">Proyectos</a></li>
                    <li><a href="#skills">Habilidades</a></li>
                    <li><a href="#contact">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Sección Principal -->
    <section id="home" class="hero">
        <div class="container">
            <img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=774&q=80" alt="Foto de perfil" class="profile-img">
            <h2>Alex Rodríguez</h2>
            <p>Desarrollador Full Stack con experiencia en JavaScript, React, Node.js y Python. Apasionado por crear soluciones innovadoras y código limpio.</p>
            <div class="social-links">
                <a href="https://github.com" target="_blank"><i class="fab fa-github"></i></a>
                <a href="https://linkedin.com" target="_blank"><i class="fab fa-linkedin"></i></a>
                <a href="https://twitter.com" target="_blank"><i class="fab fa-twitter"></i></a>
                <a href="mailto:alex@ejemplo.com"><i class="fas fa-envelope"></i></a>
            </div>
        </div>
    </section>

    <!-- Sección de Proyectos -->
    <section id="projects" class="projects">
        <div class="container">
            <h2 class="section-title">Mis Proyectos</h2>
            <div class="projects-grid">
                <div class="project-card">
                    <h3>E-Commerce Platform</h3>
                    <p>Plataforma de comercio electrónico completa con carrito de compras, autenticación de usuarios y sistema de pagos.</p>
                    <div class="tech-stack">
                        <span class="tech">React</span>
                        <span class="tech">Node.js</span>
                        <span class="tech">MongoDB</span>
                        <span class="tech">Stripe</span>
                    </div>
                    <div class="project-links">
                        <a href="#"><i class="fab fa-github"></i> Código</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>
                
                <div class="project-card">
                    <h3>Task Manager App</h3>
                    <p>Aplicación de gestión de tareas con arrastrar y soltar, categorías, etiquetas y recordatorios.</p>
                    <div class="tech-stack">
                        <span class="tech">Vue.js</span>
                        <span class="tech">Express</span>
                        <span class="tech">PostgreSQL</span>
                        <span class="tech">Socket.io</span>
                    </div>
                    <div class="project-links">
                        <a href="#"><i class="fab fa-github"></i> Código</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>
                
                <div class="project-card">
                    <h3>Weather Dashboard</h3>
                    <p>Panel de control del clima con pronósticos actuales, mapas interactivos y alertas meteorológicas.</p>
                    <div class="tech-stack">
                        <span class="tech">JavaScript</span>
                        <span class="tech">Chart.js</span>
                        <span class="tech">API REST</span>
                        <span class="tech">CSS Grid</span>
                    </div>
                    <div class="project-links">
                        <a href="#"><i class="fab fa-github"></i> Código</a>
                        <a href="#"><i class="fas fa-external-link-alt"></i> Demo</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Sección de Habilidades -->
    <section id="skills" class="skills">
        <div class="container">
            <h2 class="section-title">Habilidades Técnicas</h2>
            <div class="skills-grid">
                <div class="skill-category">
                    <h3>Frontend</h3>
                    <ul class="skill-list">
                        <li><i class="fab fa-html5"></i> HTML5 & CSS3</li>
                        <li><i class="fab fa-js"></i> JavaScript (ES6+)</li>
                        <li><i class="fab fa-react"></i> React & Redux</li>
                        <li><i class="fab fa-vuejs"></i> Vue.js</li>
                        <li><i class="fab fa-sass"></i> SASS/SCSS</li>
                    </ul>
                </div>
                
                <div class="skill-category">
                    <h3>Backend</h3>
                    <ul class="skill-list">
                        <li><i class="fab fa-node-js"></i> Node.js & Express</li>
                        <li><i class="fab fa-python"></i> Python & Django</li>
                        <li><i class="fas fa-database"></i> MongoDB & Mongoose</li>
                        <li><i class="fas fa-server"></i> PostgreSQL & MySQL</li>
                        <li><i class="fas fa-bolt"></i> REST APIs</li>
                    </ul>
                </div>
                
                <div class="skill-category">
                    <h3>Herramientas</h3>
                    <ul class="skill-list">
                        <li><i class="fab fa-git-alt"></i> Git & GitHub</li>
                        <li><i class="fab fa-docker"></i> Docker</li>
                        <li><i class="fab fa-aws"></i> AWS</li>
                        <li><i class="fas fa-terminal"></i> CLI & Bash</li>
                        <li><i class="fas fa-tasks"></i> Agile/Scrum</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <div class="container">
            <div class="contact-info">
                <h3>Contacto</h3>
                <div class="contact-links">
                    <a href="mailto:alex@ejemplo.com"><i class="fas fa-envelope"></i> alex@ejemplo.com</a>
                    <a href="https://github.com/alexrodriguez" target="_blank"><i class="fab fa-github"></i> github.com/alexrodriguez</a>
                    <a href="https://linkedin.com/in/alexrodriguez" target="_blank"><i class="fab fa-linkedin"></i> linkedin.com/in/alexrodriguez</a>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 Alex Rodríguez. Todos los derechos reservados.</p>
                <p>Esta página es un ejemplo de perfil para GitHub.</p>
            </div>
        </div>
    </footer>

    <script>
        // Suavizar el desplazamiento al hacer clic en los enlaces del menú
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetSection = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetSection.offsetTop - 80,
                    behavior: 'smooth'
                });
            });
        });
        
        // Actualizar año en el copyright
        document.querySelector('.copyright p').innerHTML = `&copy; ${new Date().getFullYear()} Alex Rodríguez. Todos los derechos reservados.`;
    </script>
</body>
</html>