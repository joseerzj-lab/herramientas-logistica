# Herramientas de logística

![JavaScript](https://img.shields.io/badge/JavaScript-18181B?logo=javascript)
![React](https://img.shields.io/badge/React-18181B?logo=react)
![Leaflet](https://img.shields.io/badge/Leaflet-18181B?logo=leaflet)
![Excel](https://img.shields.io/badge/Excel-SheetJS-18181B)
![Ruteo](https://img.shields.io/badge/ruteo-2_h_→_30_min-16A34A)

Doce herramientas web para la operación diaria de transporte: preparar el ruteo, auditar rutas y seguir las entregas. Funcionan en el navegador, sin instalar nada.

**[Abrir las herramientas](https://joseerzj-lab.github.io/herramientas-logistica/)**

![Menú con las doce herramientas](docs/img/index.png)

## Qué problema resuelven

El ruteo diario exigía copiar, cruzar y dar formato a varias planillas a mano. Con estas herramientas, el proceso bajó de unas 2 horas a 30 minutos.

```mermaid
flowchart LR
    A[Base de pedidos en Excel] --> B[Pre ruteo]
    B --> C[SimpliRoute]
    C --> D[Post ruteo]
    D --> E[Archivos para la operación]
    C --> F[Auditoría en mapa]
    C --> G[Seguimiento de rutas]
```

## Herramientas

### Ruteo

| Herramienta | Qué hace |
|---|---|
| [Ruteo PM](RUTEOPM.html) | Reúne tablas pegadas desde Excel, las cruza con el plan y detecta duplicados |
| [Ruteo HD](RUTEOHD.html) | Prepara los archivos para SimpliRoute y procesa el plan resultante |
| [Ruteo 24 h](RUTEO24HRS.html) | Pre y post ruteo de los pedidos de 24 horas |
| [Asignador PREOLA](PREOLAREGIONES.html) | Asigna pedidos a lineales según topes de cantidad y volumen |
| [Generar Resumen PM](GENERARRESUMEN.html) | Resume los pedidos por vehículo |

### Control y seguimiento

| Herramienta | Qué hace |
|---|---|
| [Auditoría de Rutas](AUDITORIARUTAS.html) | Muestra en un mapa las entregas cuyas coordenadas no calzan con su comuna |
| [Monitoreo de Rutas](MONITOREORUTAS.html) | Mapa, horarios e incidencias de las rutas |
| [Avance en Ruta](REPORTERUTAS.html) | Reporte del avance de las entregas |
| [ISOs No Despachadas](ASIGNACIONGEO.html) | Identifica pedidos sin patente o duplicados |

### Indicadores y reportes

| Herramienta | Qué hace |
|---|---|
| [Actualizar OTIF](ACTUALIZAROTIF.html) | Calcula el OTIF desde un reporte CSV |
| [Calculadora Leadtime](CALCULOLEADTIME.html) | Calcula los días hasta la entrega, con semáforo |
| [Filtro Geosort](ADHERENCIACSV.html) | Filtra los pedidos de e-commerce y los exporta a Excel |

## Tecnologías

- HTML, CSS y JavaScript
- SheetJS para leer y exportar Excel
- Leaflet para los mapas
- React y Recharts en los reportes de avance
- API de SimpliRoute

Cada herramienta es un solo archivo HTML. Desarrollado con apoyo de Claude Code.

## Cómo usarlo

Abre la página publicada o descarga el repositorio y abre `index.html`. El repositorio no incluye datos de la operación: cada herramienta trabaja con los archivos que carga el usuario. Las que consultan SimpliRoute requieren un token propio.

## Autor

José Rodríguez Jara, egresado de Ingeniería Civil Industrial (USACH) · [LinkedIn](https://www.linkedin.com/in/joseerzj)
