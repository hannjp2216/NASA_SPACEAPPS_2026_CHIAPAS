# LUM

## Summary

Lum es una plataforma que ayuda a agricultores mexicanos a decidir qué cultivar y cuándo regar. Combina datos satelitales de NASA POWER, SMAP y MODIS con el modelo FAO-56 para evaluar siete cultivos según clima, humedad y suelo. Reduce el riesgo de pérdidas, optimiza el agua y hace accesible la información satelital.

## Project Details

**¿Qué hace y cómo funciona?**

Lum es una plataforma web que desarrollamos para que los agricultores sepan qué cultivar y cuándo regar sin capturar datos meteorológicos. El usuario marca su terreno en un mapa y elige su tipo de suelo y su fuente de agua. Nuestro servidor consulta la NASA POWER API (temperatura, precipitación, humedad relativa y radiación solar) y, con esos datos, calculamos la humedad volumétrica del suelo siguiendo los coeficientes de SMAP. Después, un motor basado en FAO-56 puntúa 7 cultivos de 0 a 100 según temperatura, suelo, disponibilidad de agua y ventana de siembra. Lum muestra una lista de cultivos ordenada por aptitud, con razones, alertas y un diagnóstico de riego con nivel de urgencia (regar hoy, esperar lluvia o no regar). También incluye seguimiento por terreno, historial de riegos, pronóstico y gráficas.

**Beneficios e impacto previsto**

Con Lum ponemos la información satelital de la NASA al alcance de agricultores sin experiencia técnica, para que decidan con datos y no solo por intuición. Esperamos reducir el desperdicio de agua, disminuir el riesgo de pérdidas por sembrar fuera de época o en condiciones inadecuadas, y mejorar la planeación y rotación de cultivos. Cada recomendación incluye sus razones, así que el agricultor entiende por qué Lum le sugiere algo.

**Herramientas y tecnologías**

- Frontend: React, Tailwind CSS y recharts para las gráficas.
- Backend: Node.js, con una caché SQLite de 6 horas para no saturar la API.
- Datos y servicios: NASA POWER API y Nominatim/OpenStreetMap para la geocodificación directa e inversa.
- Base de datos: MySQL para la versión de producción.
- Diseño y desarrollo: Figma, Visual Studio Code y GitHub, con apoyo de IA para prototipar la interfaz.

**Qué lo hace creativo**

Diseñamos Lum como un motor determinístico y explicable, no como una caja negra: cada puntaje se puede rastrear hasta una regla agronómica. Combinamos tres fuentes satelitales con el estándar FAO-56 y las traducimos a un lenguaje simple. Además, el buscador se actualiza solo cuando se arrastra el pin en el mapa, así que el flujo requiere muy pocos pasos.

**Factores que consideramos**

- Facilidad de uso para agricultores con poca experiencia tecnológica.
- Funcionamiento aun sin conexión a la API, mediante un modelo de respaldo.
- Transparencia sobre las limitaciones: la humedad SMAP es una estimación local calibrada, no una descarga directa del satélite, y NASA POWER entrega promedios climatológicos, no pronósticos. En la versión productiva integraremos SMAP L4 de NSIDC y un pronóstico extendido.
- Adaptación a México, con búsqueda de ubicaciones limitada al país y cultivos comunes del territorio.
- Un catálogo ampliable: hoy cubre 7 cultivos y planeamos llegar a más de 25 con datos de SIAP.

## NASA Data

[NASA Power](https://power.larc.nasa.gov/api/temporal/)

[NASA Gov](https://www.nasa.gov/)

[AppEEARS](https://appeears.earthdatacloud.nasa.gov/api/)

## Space Agency Partner & Other Data

[basemaps](https://basemaps-api.arcgis.com/arcgis/rest/services/](https://basemaps-api.arcgis.com/arcgis/rest/services/)
