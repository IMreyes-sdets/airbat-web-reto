# Airbat Services SRL — REBOOT

Reto individual: Hackeando el Futuro de una Pyme. Proyecto académico de Lenguaje de Programación III, UASD.

## Concepto
Airbat recupera su presencia digital después de una desaparición ficticia. Se conserva el nombre, logo, fotografía y servicios del proyecto original y se incorpora una identidad visual de recuperación digital. El incidente y las evidencias son simulados.

## Ejecución
No necesita Node.js, dependencias ni base de datos. Abre `index.html` o utiliza Live Server de VS Code. Alternativamente, desde la raíz: `python -m http.server 8000`, y abre `http://localhost:8000`.

## Estructura y requisitos
- `index.html`: historia del misterio, pantalla inicial de error recuperable y easter egg (archivo 07).
- `servicios.html`: venta, instalación, mantenimiento, reparación, cotizador orientativo y consulta meteorológica.
- `contacto.html`: canales de contacto, formulario que prepara un mensaje de WhatsApp y evidencias ficticias descargables.
- `estilos.css`: diseño responsive, colores, animación glitch, modo claro/oscuro y reducción de movimiento.
- `app.js`: recuperación, asistente virtual local con respuestas predefinidas, validaciones, cotizador y consumo de Open-Meteo.
- `logo-nav.svg`, `negocio.png`, `negocio.webp`: recursos originales y copia optimizada de la fotografía.
- `evidencias.txt`: expediente narrativo descargable.

## Extras
Modo oscuro persistente mediante localStorage; API externa Open-Meteo (temperatura y humedad de Santo Domingo). La consulta es bajo demanda, con manejo de error y timeout. Enlace de búsqueda de dirección en Google Maps. El cotizador utiliza precios ficticios; no es una oferta comercial.

## Resiliencia y límites
La navegación y los servicios funcionan sin la API meteorológica. Los canales directos siguen visibles y el formulario no almacena datos ni afirma haber enviado un mensaje: el cliente confirma el envío en WhatsApp. No hay backend ni autenticación, y no se simulan protecciones reales contra ataques. Para un negocio real se recomendarían copias de seguridad, MFA, monitoreo y un plan de recuperación. El chatbot no utiliza IA externa. La información comercial se conserva del proyecto original y no ha sido verificada independientemente.

## Verificación manual
1. Abrir en una sesión nueva: aparece el error ficticio; pulsar Restaurar Airbat.
2. Navegar entre Historia, Servicios y Contacto. Repetir la simulación desde Historia.
3. Abrir el archivo 07 para descubrir el secreto.
4. Consultar servicios y horario mediante AIRA.
5. Cambiar modo oscuro y navegar: la preferencia se conserva.
6. Calcular mantenimiento para dos equipos: RD$3,000 (simulado).
7. Consultar clima; verificar el mensaje alternativo si no hay conexión.
8. Completar el formulario y comprobar que genera el enlace de WhatsApp, sin enviar automáticamente.
9. Revisar la navegación por teclado y el diseño móvil.

Repositorio: https://github.com/IMreyes-sdets/airbat-web-reto
