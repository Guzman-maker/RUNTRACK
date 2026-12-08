# RUNTRACK 2.1

PWA de planificación de recorridos y registro manual de actividad.

## Cambios de la versión 2.1
- Explorador de mapa inmersivo, oscuro y adaptado a móvil.
- Cartografía base Esri World Dark Gray Canvas con etiquetas; fuentes cartográficas de Esri y OpenStreetMap.
- Trazados en naranja, marcadores SVG originales y controles flotantes.
- Generación de hasta tres circuitos desde el punto de salida, con distancias objetivo de 3, 5, 8 o 12 km.
- Los circuitos se calculan mediante BRouter y caminos disponibles en OpenStreetMap; se selecciona uno y se analiza su elevación con Open-Meteo.
- Se mantiene el cronómetro manual. No hay seguimiento GPS durante la actividad.

## Cómo funciona
1. Abre la PWA con conexión y permite una consulta puntual de ubicación para centrar el mapa, o marca la salida manualmente.
2. Selecciona distancia objetivo y pulsa **Generar**.
3. Elige uno de los circuitos propuestos. Revisa el trazado y el terreno antes de salir.
4. Pulsa **Iniciar recorrido** y **Finalizar recorrido** para medir el tiempo.
5. RUNTRACK calcula ritmo y velocidad usando la distancia de la ruta seleccionada y el tiempo medido.

## Servicios y límites
- Mapa: Esri World Dark Gray Canvas. Requiere conexión a Internet y respeta la atribución visible.
- Red vial y ruteo: BRouter sobre datos de OpenStreetMap. Los tres circuitos son propuestas algorítmicas; no usan el historial de popularidad de Strava ni datos de actividad comunitaria.
- Elevación: Open-Meteo Elevation; los valores y pendientes son estimaciones.
- La distancia se calcula sobre la ruta propuesta, no sobre el trayecto real. Si te desvías, velocidad y ritmo no reflejarán la distancia recorrida realmente.
- BRouter puede fallar o no encontrar caminos adecuados en algunas zonas. Comprueba seguridad, accesos y superficie antes de usar una ruta.
- Frecuencia cardíaca manual; no hay integración con reloj o banda.
- Historial almacenado localmente en el dispositivo.

## Ejecutar
Sirve esta carpeta desde HTTPS o localhost. Por ejemplo:

```bash
python -m http.server 8080
```

Abre `http://localhost:8080`.
