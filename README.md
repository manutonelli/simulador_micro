# 🚌 Micrero: La Plata

**Simulador de colectivos urbanos en 3D ambientado en La Plata, Buenos Aires, Argentina.**

Recorré las calles, avenidas, diagonales y plazas del casco urbano, manejá distintos recorridos de colectivos, respetá las paradas y explorá la ciudad a tu ritmo.

## Características

- Mapa 3D georreferenciado a partir de datos de OpenStreetMap.
- Calles, avenidas, ramblas, diagonales, semáforos y ciclovías.
- Lugares emblemáticos como Plaza Moreno, la Catedral, Plaza Italia, Plaza San Martín y la estación de trenes.
- Seis recorridos de colectivos: Norte 10, Este 13, Este 10, Oeste 17, Sur 19 y 506 ramal 40.
- Pasajeros, paradas, horarios, confort, infracciones y legajo del conductor.
- Modo paseo libre con 30 puntos de salida.
- Tránsito simulado, autos estacionados y peatones.
- Turnos de mañana, hora pico y noche; clima seco o lluvia.
- Cámaras exterior, interior de cabina y aérea.
- Guardado local de la partida.

## Cómo jugar

1. Descargá o cloná este repositorio.
2. Abrí el archivo `index.html` en un navegador con soporte para WebGL.
3. Elegí una línea, un turno y el clima, o iniciá un paseo libre.

No requiere instalar dependencias ni ejecutar un servidor. El juego también puede publicarse mediante GitHub Pages desde la rama `main`.

## Controles

| Tecla | Acción |
| --- | --- |
| W / ↑ | Acelerar |
| S / ↓ | Frenar y dar marcha atrás |
| A / ← | Doblar a la izquierda |
| D / → | Doblar a la derecha |
| E / Espacio | Abrir o cerrar puertas |
| H | Bocina |
| C | Cambiar cámara |
| M | Activar o desactivar sonido |
| P / Esc | Pausar |
| V | Dirección asistida |
| R | Mostrar u ocultar la guía del recorrido |
| J / L | Intermitentes izquierdo y derecho |

## Jugar desde el celular

El simulador se adapta a pantallas verticales y horizontales. En dispositivos táctiles los controles aparecen automáticamente:

- Flechas: doblar a izquierda o derecha. Se pueden mantener presionadas mientras se acelera o frena.
- Gas y freno: aceleración, frenado y marcha atrás.
- Bocina, puertas, cámara e intermitentes: accesos directos.
- Botón de pausa: continuar, reiniciar, guardar y salir o cambiar opciones.
- El menú permite elegir gráficos **Fluido** (predeterminado en celulares) o **Detalle**, según el rendimiento del dispositivo.

Para una vista más amplia de la calle, se recomienda jugar con el celular en posición horizontal. Se necesita un navegador con WebGL habilitado; el rendimiento depende del dispositivo.

## Tecnología

- HTML, CSS y JavaScript.
- Three.js y WebGL para el renderizado 3D.
- Canvas para texturas, minimapa e instrumentos de cabina.
- LocalStorage para guardar el progreso.
- Carga dinámica de sectores de la ciudad para mejorar el rendimiento.

## Datos y créditos

La geometría urbana y los datos cartográficos provienen de [OpenStreetMap](https://www.openstreetmap.org/copyright), © colaboradores de OpenStreetMap, bajo licencia ODbL. Three.js utiliza la licencia MIT.

Los detalles fotográficos de edificios emblemáticos se basan en imágenes de Wikimedia Commons con licencias Creative Commons. Sus autores y licencias se detallan dentro del juego, en la sección de créditos.

Las fachadas, los vehículos, parte del mobiliario urbano, el tráfico, los horarios y los pasajeros son recreaciones y simulaciones. No se trata de un relevamiento fotográfico exacto de toda la ciudad ni de un servicio oficial de transporte.

## Estado del proyecto

**Versión 4.1 — Ciudad móvil.** En desarrollo.

Próximas mejoras previstas: aumentar el detalle de las fachadas y los colectivos, mejorar las físicas de conducción y ampliar la cobertura de elementos urbanos reales.

Proyecto independiente, sin afiliación con las empresas de transporte ni con la Municipalidad de La Plata.
