# servicios-contables-alvares* {
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Servicios Contables Alvares</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>

<!-- Botón WhatsApp -->
<a href="https://wa.me/50236023487" class="whatsapp" target="_blank">💬</a>

<header>
    <div class="logo">Servicios Contables Alvares</div>
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#servicios">Servicios</a>
        <a href="#clientes">Clientes</a>
        <a href="#contacto">Contacto</a>
    </nav>
</header>

<section id="inicio" class="hero">
    <h1>Soluciones Contables Profesionales</h1>
    <p>Atención contable, financiera y tributaria en Guatemala</p>
    <a href="#contacto" class="btn">Solicitar Asesoría</a>
</section>

<section id="servicios">
    <h2>Nuestros Servicios</h2>
    <div class="cards">
        <div class="card">
            <h3>Contabilidad General</h3>
            <p>Registro contable conforme a la normativa vigente en Guatemala.</p>
        </div>
        <div class="card">
            <h3>Estados Financieros</h3>
            <p>Balance general, estado de resultados y flujo de efectivo.</p>
        </div>
        <div class="card">
            <h3>Cartas de Ingresos</h3>
            <p>Certificaciones para trámites bancarios, legales y personales.</p>
        </div>
        <div class="card">
            <h3>Servicios Tributarios</h3>
            <p>Declaraciones ante SAT, asesoría fiscal y cumplimiento tributario.</p>
        </div>
        <div class="card">
            <h3>Asesoría Financiera</h3>
            <p>Planeación y análisis financiero para la toma de decisiones.</p>
        </div>
    </div>
</section>

<section id="clientes" class="clientes">
    <h2>Atendemos a</h2>
    <ul>
        <li>✔ Personas Individuales</li>
        <li>✔ Pequeñas y Medianas Empresas</li>
        <li>✔ Grandes Empresas</li>
    </ul>
</section>

<section id="contacto">
    <h2>Contáctanos</h2>

    <form class="formulario">
        <input type="text" placeholder="Nombre completo" required>
        <input type="email" placeholder="Correo electrónico" required>
        <input type="tel" placeholder="Teléfono">
        <textarea placeholder="Mensaje" required></textarea>
        <button type="submit">Enviar Consulta</button>
    </form>

    <p class="info">
        📧 contacto@servicioscontablesalvares.com <br>
        📞 +502 3602 3487
    </p>
</section>

<section class="legal">
    <h2>Compromiso Legal y Confidencialidad</h2>
    <p>
        Servicios Contables Alvares garantiza la confidencialidad absoluta de la
        información financiera de sus clientes, cumpliendo con las leyes fiscales
        y mercantiles vigentes en la República de Guatemala.
    </p>
    <p>
        Toda la información proporcionada es utilizada únicamente para fines
        contables y tributarios, bajo principios de ética profesional y
        responsabilidad.
    </p>
</section>

<footer>
    <p>© 2026 Servicios Contables Alvares | Guatemala</p>
</footer>

</body>
</html>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: 'Segoe UI', Arial, sans-serif;
    background: #f4f6f8;
    color: #333;
}

/* WhatsApp */
.whatsapp {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: #25D366;
    color: white;
    font-size: 28px;
    padding: 15px;
    border-radius: 50%;
    text-decoration: none;
    z-index: 1000;
}

/* Header */
header {
    background: #1f2933;
    color: white;
    padding: 20px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
}

nav a {
    color: white;
    margin-left: 15px;
    text-decoration: none;
}

/* Hero */
.hero {
    background: linear-gradient(to right, #1f2933, #3a4a5e);
    color: white;
    text-align: center;
    padding: 90px 20px;
}

.btn {
    background: #d4af37;
    color: #1f2933;
    padding: 12px 25px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 4px;
}

/* Sections */
section {
    max-width: 1100px;
    margin: 30px auto;
    background: white;
    padding: 60px 30px;
}

h2 {
    text-align: center;
    margin-bottom: 40px;
}

/* Cards */
.cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 25px;
}

.card {
    background: #f1f3f6;
    padding: 25px;
    border-left: 5px solid #d4af37;
}

/* Clientes */
.clientes ul {
    list-style: none;
    text-align: center;
    padding: 0;
}

.clientes li {
    font-size: 18px;
    margin: 10px 0;
}

/* Formulario */
.formulario {
    display: grid;
    gap: 15px;
    max-width: 500px;
    margin: auto;
}

.formulario input,
.formulario textarea {
    padding: 12px;
    border: 1px solid #ccc;
    border-radius: 4px;
}

.formulario button {
    background: #1f2933;
    color: white;
    padding: 12px;
    border: none;
    cursor: pointer;
}

.info {
    text-align: center;
    margin-top: 30px;
}

/* Legal */
.legal {
    background: #eef1f4;
}

/* Footer */
footer {
    background: #1f2933;
    color: white;
    text-align: center;
    padding: 20px;
}

/* Responsive */
@media (max-width: 768px) {
    header {
        flex-direction: column;
        text-align: center;
    }

    nav {
        margin-top: 15px;
    }
}

