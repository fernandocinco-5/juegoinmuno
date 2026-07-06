# juegoinmuno
Simulador Cinemático de Especificidad Antígeno-Anticuerpo (2D)

Simulador interactivo basado en navegador que modela la cinética de interacciones moleculares inmunológicas utilizando el modelo de "llave-cerradura". Diseñado como herramienta de apoyo didáctico para ilustrar conceptos de afinidad y especificidad a nivel de epítopo-paratopo.

Fundamento Biológico y Físico

El simulador implementa un motor cinemático en 2D desarrollado nativamente con la API de <canvas> que evalúa:

Cinemática: Las partículas presentan un movimiento browniano bidimensional simplificado con vectores de velocidad iniciales aleatorios y rebotes elásticos en los límites del sistema.

Repulsión Estérica: Las colisiones entre moléculas incompatibles (o de la misma naturaleza) se resuelven matemáticamente mediante la conservación del momento y la energía cinética (colisiones elásticas perfectas).

Acoplamiento y Afinidad: Al detectarse una colisión entre un antígeno y un anticuerpo, se evalúa su complementariedad geométrica (Isotipo A / Isotipo B). Si son afines, ocurre un acoplamiento inelástico, bloqueando sus coordenadas relativas y rotando como un inmunocomplejo único y masivo.

Características Principales

Interfaz de Control en Tiempo Real: Permite la inyección y eliminación controlada de anticuerpos y antígenos libres de tipo A (triangulares) y B (circulares).

Métricas Dinámicas: Seguimiento en pantalla de moléculas libres y recuento de inmunocomplejos formados.

Accesibilidad Visual: Paleta de colores basada en el estándar Okabe-Ito, optimizada para dicromacias y monocromacias. La interfaz gráfica simula un entorno de microscopía de campo oscuro para facilitar el contraste y la atención del alumno.

Zero Dependencies: Implementado en un archivo único (HTML, CSS integrado y Vanilla JS). No requiere de librerías externas ni configuración de servidor.

Uso y Ejecución

Al ser una aplicación de lado del cliente y autocontenida, la ejecución es directa:

Clonar el repositorio o descargar el archivo simulador_inmunologico_v2.html.

Abrir el archivo directamente en cualquier navegador web moderno (Chrome, Firefox, Safari, Edge).

Estructura del Código

El motor de simulación opera en un bucle principal (requestAnimationFrame) que ejecuta la detección de colisiones espaciales mediante círculos delimitadores (bounding circles) de complejidad temporal $O(n^2)$.

Las entidades se definen mediante programación orientada a objetos (clases Particle e ImmuneComplex), encapsulando sus vectores de estado, lógicas de rotación, actualización de posiciones y métodos de trazado gráfico vectorial de polígonos personalizados.

Licencia

MIT License
