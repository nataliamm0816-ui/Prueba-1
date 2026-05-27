<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Invitación Exclusiva | Desayuno Empresarial</title>
    
    <!-- Google Fonts: Poppins (moderna y limpia) y Lora (elegante para títulos) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Lora:wght@600&family=Poppins:wght@400;500;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome para los iconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.2.0/css/all.min.css">

    <style>
        /* --- VARIABLES DE DISEÑO (PARA FÁCIL EDICIÓN) --- */
        :root {
            --primary-color: #0A2342; /* Azul marino oscuro, corporativo */
            --secondary-color: #D4AF37; /* Dorado, para acentos de lujo */
            --light-color: #F4F7F6; /* Gris muy claro, para fondos */
            --text-color: #333333;
            --font-main: 'Poppins', sans-serif;
            --font-headings: 'Lora', serif;
        }

        /* --- RESETEO Y ESTILOS GENERALES --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-main);
            color: var(--text-color);
            line-height: 1.6;
            background-color: #ffffff;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 0 20px;
        }

        h1, h2, h3 {
            font-family: var(--font-headings);
            color: var(--primary-color);
            line-height: 1.2;
        }

        section {
            padding: 80px 0;
        }

        /* --- SECCIÓN HERO --- */
        .hero {
            background: linear-gradient(rgba(10, 35, 66, 0.8), rgba(10, 35, 66, 0.8)), 
                        url('https://images.unsplash.com/photo-1552664730-d307ca884978?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1170&q=80') no-repeat center center/cover;
            height: 100vh;
            color: white;
            display: flex;
            align-items: center;
            text-align: center;
            padding: 0 20px;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            color: #ffffff;
        }

        .hero-content .date {
            font-size: 1.5rem;
            font-weight: 500;
            color: var(--secondary-color);
            margin-bottom: 1.5rem;
        }

        .hero-content p {
            font-size: 1.2rem;
            max-width: 600px;
            margin: 0 auto 2rem auto;
            opacity: 0.9;
        }

        .btn {
            display: inline-block;
            padding: 15px 35px;
            background-color: var(--secondary-color);
            color: var(--primary-color);
            font-family: var(--font-main);
            font-weight: 700;
            text-decoration: none;
            border-radius: 50px;
            transition: all 0.3s ease;
            cursor: pointer;
            border: none;
            font-size: 1rem;
        }

        .btn:hover {
            background-color: #fff;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        /* --- SECCIÓN DETALLES --- */
        .details {
            background-color: var(--light-color);
        }

        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            text-align: center;
        }

        .details-item i {
            font-size: 3rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .details-item h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        /* --- SECCIÓN DE REGISTRO (FORMULARIO) --- */
        .registration {
            background-color: #ffffff;
        }

        .registration .container {
            max-width: 600px;
            text-align: center;
        }

        .registration h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .registration-form {
            background-color: #f9f9f9;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            margin-top: 2rem;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--primary-color);
        }

        .form-group input {
            width: 100%;
            padding: 15px;
            border: 1px solid #ccc;
            border-radius: 5px;
            font-family: var(--font-main);
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .privacy-note {
            font-size: 0.85rem;
            color: #777;
            margin-top: 15px;
        }
        
        /* Mensaje de éxito (oculto por defecto) */
        .success-message {
            display: none;
            padding: 20px;
            background-color: #e8f5e9;
            border: 1px solid #4caf50;
            color: #2e7d32;
            border-radius: 5px;
            font-weight: 500;
        }
        
        .success-message i {
            font-size: 2rem;
            margin-bottom: 10px;
            color: #4caf50;
        }

        /* --- FOOTER --- */
        footer {
            background-color: var(--primary-color);
            color: #ffffff;
            text-align: center;
            padding: 40px 20px;
        }

        footer p {
            opacity: 0.8;
        }

        /* --- RESPONSIVE DESIGN (PARA MÓVILES) --- */
        @media (max-width: 768px) {
            .hero-content h1 {
                font-size: 2.5rem;
            }
            .hero-content .date {
                font-size: 1.2rem;
            }
            section {
                padding: 60px 0;
            }
            .registration-form {
                padding: 30px 20px;
            }
        }
    </style>
</head>
<body>

    <!-- SECCIÓN 1: HERO -->
    <header class="hero">
        <div class="hero-content">
            <h1>Conectando Líderes, Forjando el Futuro</h1>
            <div class="date"><i class="far fa-calendar-alt"></i> 7 de Diciembre</div>
            <p>Únase a nosotros para un desayuno empresarial exclusivo, donde las ideas más innovadoras y las oportunidades de negocio cobran vida.</p>
            <a href="#registro" class="btn">Confirmar mi asistencia</a>
        </div>
    </header>

    <main>
        <!-- SECCIÓN 2: DETALLES -->
        <section class="details">
            <div class="container">
                <div class="details-grid">
                    <div class="details-item">
                        <i class="fas fa-users"></i>
                        <h3>Networking de Alto Nivel</h3>
                        <p>Conecte con directivos y emprendedores de primer nivel en un ambiente exclusivo.</p>
                    </div>
                    <div class="details-item">
                        <i class="fas fa-lightbulb"></i>
                        <h3>Ideas Inspiradoras</h3>
                        <p>Participe en una charla sobre las tendencias que están moldeando el futuro de los negocios.</p>
                    </div>
                    <div class="details-item">
                        <i class="fas fa-handshake"></i>
                        <h3>Oportunidades de Crecimiento</h3>
                        <p>Descubra nuevas alianzas estratégicas y proyectos que impulsarán su empresa al siguiente nivel.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECCIÓN 3: FORMULARIO DE REGISTRO -->
        <section id="registro" class="registration">
            <div class="container">
                <h2>Reserve su Lugar</h2>
                <p>Las plazas son limitadas para garantizar una experiencia exclusiva. Confirme su asistencia a través del siguiente formulario.</p>
                
                <div class="registration-form" id="registrationFormContainer">
                    <form id="registrationForm">
                        <div class="form-group">
                            <label for="nombre">Nombre Completo</label>
                            <input type="text" id="nombre" name="nombre" placeholder="Ej: Ana García" required>
                        </div>
                        <div class="form-group">
                            <label for="cedula">Cédula de Identidad</label>
                            <input type="text" id="cedula" name="cedula" placeholder="Ej: V-12345678" required>
                        </div>
                        <div class="form-group">
                            <label for="telefono">Teléfono de Contacto</label>
                            <input type="tel" id="telefono" name="telefono" placeholder="Ej: +58 414 123 4567" required>
                        </div>
                        <button type="submit" class="btn">Confirmar Asistencia</button>
                        <p class="privacy-note">Tus datos están seguros con nosotros. Los usaremos únicamente para la gestión de este evento.</p>
                    </form>
                </div>

                <!-- Mensaje de éxito (se mostrará con JS) -->
                <div class="success-message" id="successMessage">
                    <i class="fas fa-check-circle"></i>
                    <h3>¡Gracias por confirmar!</h3>
                    <p>Su asistencia ha sido registrada exitosamente. Nos vemos el 7 de diciembre.</p>
                </div>

            </div>
        </section>
    </main>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <p>&copy; 2023 Su Empresa. Todos los derechos reservados.</p>
            <p>Contáctenos: contacto@suempresa.com | +58 212 555 1234</p>
        </div>
    </footer>

    <script>
        // --- SCRIPT PARA LA EXPERIENCIA DE USUARIO (UX) ---

        // 1. Desplazamiento suave al hacer clic en el botón "Confirmar mi asistencia"
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if(target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // 2. Manejo del envío del formulario para mostrar un mensaje de éxito
        const form = document.getElementById('registrationForm');
        const formContainer = document.getElementById('registrationFormContainer');
        const successMessage = document.getElementById('successMessage');

        form.addEventListener('submit', function(event) {
            // Previene el envío real del formulario (que recargaría la página)
            event.preventDefault();

            // Oculta el formulario
            formContainer.style.display = 'none';

            // Muestra el mensaje de éxito con una animación sutil
            successMessage.style.display = 'block';
            successMessage.style.opacity = '0';
            setTimeout(() => {
                successMessage.style.transition = 'opacity 0.5s ease-in';
                successMessage.style.opacity = '1';
            }, 100);

            // Aquí iría el código para enviar los datos a un servidor (usando fetch, por ejemplo)
            // Por ahora, solo simulamos la confirmación.
            console.log("Formulario enviado. Datos:", {
                nombre: document.getElementById('nombre').value,
                cedula: document.getElementById('cedula').value,
                telefono: document.getElementById('telefono').value
            });
        });
    </script>

</body>
</html>
