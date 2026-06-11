Navbar – Implementación
Descripción
Se desarrolló una navbar simple y funcional para una landing, compuesta por:
• Un enlace de retorno a la página principal (panel inicial)
• Un botón de contacto a WhatsApp
El objetivo principal era que la Navbar tuviera un boton de regreso al panel inicial para que el usuario no se sienta “atrapado” en la landing.

Estructura HTML
La barra de navegación se construyó utilizando etiquetas semánticas:

<header>
<nav>
<a href="../suenosimple/index.html">Volver</a>
<a href="https://wa.me/5491100000000" class="btn-ws">
<span>💬</span> Consultar por WhatsApp
</a>
</nav>
</header>
Detalles clave
•	<header>: contenedor principal de la cabecera. 
•	<nav>: define la sección de navegación. 
•	<a>: (Sueño Simple): enlace que redirige al panel inicial mediante ruta relativa. 
•	<a>: (WhatsApp): enlace externo para contacto directo. 
•	<span>: se utlizo para contener el icono dentro del botón, sin necesidad de librerías externas.

Estilos CSS – Navbar
CSS con enfoque en claridad visual, alineación y comportamiento responsive.
.nav {
display: flex;
justify-content: space-between;
align-items: center;
padding: 15px 5%;
background: #fff;
position: sticky;
top: 0;
z-index: 1000;
box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
}
Funcionalidad
• display: flex: permite alinear los elementos horizontalmente.
• justify-content: space-between: separa el logo y el botón.
• align-items: center: centra verticalmente.
• position: sticky: mantiene la navbar fija en la parte superior al hacer scroll.
• box-shadow: agrega una sombra sutil para separar visualmente del contenido.

Logo / enlace de retorno:
.logo {
font-weight: 900;
font-size: 1.4rem;
color: #0f172a;
text-decoration: none;
}

• Se utiliza un <a> como logo/enlace de retorno
• Se elimina el subrayado (text-decoration: none)
• Se refuerza visualmente con peso y tamaño de fuente
Botón de WhatsApp:
.btn-ws {
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
background: #25d366;
color: white;
padding: 8px 16px;
border-radius: 50px;
text-decoration: none;
font-size: 0.9rem;
font-weight: 600;
display: flex;
align-items: center;
gap: 8px;
}

Características
• Color oficial de WhatsApp (#25d366)
• Bordes redondeados tipo “pill”
• Uso de flex para alinear ícono (<span>) y texto
• gap para separar el ícono del texto
Responsive:

@media (max-width: 768px) {
.nav {
flex-direction: row;
}

.logo {
font-size: 16px;
}

.nav a {
font-size: 14px;
}
}

Navegación
El enlace de retorno utiliza una ruta relativa:
<a href="../suenosimple/index.html">Volver</a>
Ventajas
• Evita dependencias de entorno local (127.0.0.1)
• Facilita despliegue en producción

Decisiones de implementación
• No se utilizó <h1> ya que la navegación se basa en un enlace de retorno.
• No se implementó menú hamburguesa (estructura mínima).
• No se utilizó JavaScript (no era necesario).
• Se priorizó simplicidad y claridad.
