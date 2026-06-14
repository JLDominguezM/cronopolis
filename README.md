# Cronópolis

Atlas de accesibilidad urbana para el Área Metropolitana de Monterrey.

Cronópolis responde una pregunta simple que casi nadie puede contestar con datos en México: desde un punto cualquiera de la ciudad, ¿a dónde puedes llegar en 15, 30 o 45 minutos? Calcula isócronas (las zonas que alcanzas en un tiempo dado) sobre la red vial real y las dibuja como bandas de alcance, junto con el área cubierta, el radio y una estimación de población.

La intención es mostrar de forma visual qué tan conectada o aislada está cada colonia, un problema que la planeación urbana de Monterrey rara vez pone sobre la mesa.

![Vista de Cronópolis](docs/preview.png)

## Cómo correrlo

No necesita instalación ni servidor. Abre `index.html` en el navegador.

Por defecto corre en modo demostración, con isócronas aproximadas por radio. Para usar datos reales de la red vial:

1. Crea una cuenta gratis en https://openrouteservice.org/dev y copia tu API key.
2. Copia `config.example.js` a `config.local.js`.
3. Pega tu key dentro de `config.local.js`.
4. Recarga la página. El indicador cambia de DEMO a ORS REAL.

`config.local.js` está en `.gitignore`, así que tu clave nunca se sube al repositorio.

## Cómo se usa

Haz clic en cualquier punto del mapa para fijar el origen. Ajusta el tiempo de viaje y el modo (a pie, bici o camión) desde el panel izquierdo. El panel de lectura muestra el área, la población estimada y el radio de alcance.

## Stack

- MapLibre GL para el mapa, con tiles de CARTO sobre OpenStreetMap.
- OpenRouteService para el cálculo de isócronas reales.
- Turf.js para la geometría (área, distancias).
- HTML, CSS y JavaScript puro, sin framework ni paso de build.

## Estado

Versión 0.1, prototipo. La estimación de población usa una densidad promedio del área metropolitana, así que es solo orientativa.

Siguientes pasos:

- Población real por AGEB con datos del censo de INEGI.
- Comparar accesibilidad entre colonias para visualizar la desigualdad de acceso.
- Capa de transporte público con rutas y horarios.

## Autor

José Luis Domínguez Morales

## Licencia

MIT. Ver el archivo `LICENSE`.
