ARQUITECTURA DE SOFTWARE - VIDEOJUEGO DE PLATAFORMAS
1. PATRÓN ARQUITECTÓNICO
 - Modelo: MVC simplificado (Model-View-Controller)
 - Separación de responsabilidades en 3 capas
2. ESTRUCTURA DE ARCHIVOS
3. COMPONENTES PRINCIPALES
 A) MODELO (Datos del juego)
 - Objeto jugador: {x, y, width, height, color, speed, vy, gravedad}
 - Plataformas: Array de objetos {x, y, width}
 - Objetivo: {x, y, radius, collected}
 - Estado del juego: nivel, gameState
 B) VISTA (Renderizado)
 - Canvas HTML5 (800x500px)
 - Función dibujar(): Renderiza todos los elementos
 - CSS con efectos de perspectiva
 C) CONTROLADOR (Lógica)
 - Detección de eventos de teclado
 - Función actualizar(): Física y colisiones
 - Game Loop: requestAnimationFrame()
4. FLUJO DE EJECUCIÓN
 [Inicio] → setupLevel() → Loop Principal → [actualizar() → dibujar()] → repeat
5. TECNOLOGÍAS UTILIZADAS
 - HTML5 Canvas API
 - JavaScript ES6+
 - CSS3 con transforms y perspective
 - Web Audio API
JUSTIFICACIÓN:
Esta arquitectura permite código mantenible, escalable y con
separación clara de responsabilidades. El patrón MVC simplificado
facilita agregar nuevos niveles, personajes o mecánicas sin afectar
otras partes del código.