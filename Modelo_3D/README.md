# Modelo tridimensional

Esta carpeta reúne los archivos del modelo mecánico de la fuente de alimentación multisalida y sus recursos de visualización. El conjunto CAD permite documentar la geometría general, el panel frontal y la integración de la PCB.

## Vistas del modelo

### Vista general

<div align="center">
  <img src="Power_Suppply.png" alt="Vista general del modelo tridimensional de la fuente multisalida" width="820">
</div>

### Perspectiva del conjunto y panel frontal

<div align="center">
  <img src="Power_Suppply_Front.png" alt="Vista en perspectiva del conjunto con panel frontal y terminales" width="820">
</div>

### Integración de la PCB

<div align="center">
  <img src="Power_Suppply_PCB.png" alt="Vista tridimensional de la PCB en el conjunto de la fuente" width="820">
</div>

## Archivos disponibles

| Archivo | Formato | Descripción |
|:--|:--:|:--|
| [Power_Suppply.f3z](Power_Suppply.f3z) | F3Z | Archivo de archivo/ensamblaje de Autodesk Fusion 360 |
| [Power_Suppply.stl](Power_Suppply.stl) | STL | Exportación geométrica para visualización o fabricación |
| [Power_Suppply.png](Power_Suppply.png) | PNG | Render general del modelo |
| [Power_Suppply_Front.png](Power_Suppply_Front.png) | PNG | Vista en perspectiva del conjunto y panel frontal |
| [Power_Suppply_PCB.png](Power_Suppply_PCB.png) | PNG | Vista de la PCB integrada en el conjunto |

## Consideraciones de diseño

- El archivo F3Z debe conservarse como archivo de intercambio/archivo del proyecto de Fusion 360; para editarlo, abrirlo con una versión compatible de Autodesk Fusion.
- El STL contiene geometría exportada y no conserva por sí solo el historial paramétrico ni las restricciones del ensamblaje.
- Antes de fabricar piezas, verificar dimensiones, tolerancias, orientación, interferencias y compatibilidad del ensamblaje.
- Revisar la ventilación, la fijación de los componentes, las distancias de aislamiento y la accesibilidad de terminales y elementos de protección de acuerdo con los requisitos eléctricos y mecánicos definitivos.
- Las imágenes son representaciones CAD del diseño y no evidencia de fabricación o funcionamiento del prototipo.
- Mantener nombres y revisiones identificables al incorporar nuevas versiones.

