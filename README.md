# RUNTRACK — versión manual

PWA para diseñar una ruta en un mapa real y registrar una actividad mediante cronómetro manual. No usa GPS continuo ni rastrea al corredor durante la actividad.

## Funciones
- Consulta única de ubicación al abrir para centrar el mapa (opcional; no es seguimiento).
- Selección de salida y destino sobre mapa OpenStreetMap.
- Cálculo de ruta sugerida con perfil trekking mediante BRouter.
- Capas de mapa de calles y topográfico.
- Distancia de ruta, perfil de elevación, ascenso, descenso, altitud y pendiente estimada mediante Open-Meteo Elevation.
- Cronómetro: iniciar y finalizar manualmente.
- Velocidad media y ritmo calculados con distancia de ruta y tiempo registrado.
- Frecuencia cardíaca, tipo de actividad, esfuerzo y notas introducidos manualmente.
- Ficha final e historial local.

## Ejecutar
La geolocalización inicial requiere HTTPS o localhost. En local:
```bash
python -m http.server 8080
```
Abrir `http://localhost:8080`.

## Publicar como PWA
Subir todos los archivos a GitHub Pages, Netlify o Cloudflare Pages con HTTPS. En iPhone, abrir en Safari y usar Compartir → Añadir a pantalla de inicio.

## Límites importantes
- El GPS se consulta una sola vez al abrir para centrar el mapa. No hay `watchPosition`, trazado GPS ni localización durante la carrera.
- El tiempo es real entre pulsar iniciar y finalizar. Distancia y velocidad son estimaciones basadas en la ruta planificada; si te desvías de ella, la distancia real será distinta.
- La frecuencia cardíaca es manual y no se conecta a Apple Watch.
- El desnivel se estima con elevaciones de Open-Meteo y depende de la resolución/disponibilidad del modelo de terreno. La pendiente máxima es una estimación entre muestras, no medición topográfica certificada.
- BRouter, OpenStreetMap y Open-Meteo son servicios externos y requieren internet; están sujetos a disponibilidad y límites.
- Revisa la ruta y su seguridad antes de recorrerla; el perfil trekking puede incluir vías no aptas para correr.
- Las fichas se guardan localmente en el navegador, sin sincronización en nube.
