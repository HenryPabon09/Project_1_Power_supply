<div align="center">

  <img src="Modelo_3D/Power_Suppply.png" alt="Modelo 3D de la fuente de alimentación multisalida" width="760">

  # MULTI-OUTPUT POWER SUPPLY

  **Diseño y desarrollo de una fuente de alimentación multisalida**

  Ingeniería Mecatrónica · Universidad Tecnológica de Pereira

  <br>

  <img src="https://img.shields.io/badge/Asignatura-Dise%C3%B1o%20y%20Prototipado%20Electr%C3%B3nico-173B57?style=for-the-badge" alt="Diseño y Prototipado Electrónico">
  <img src="https://img.shields.io/badge/EDA-Altium%20Designer-176B87?style=for-the-badge" alt="Altium Designer">
  <img src="https://img.shields.io/badge/Documentaci%C3%B3n-T%C3%A9cnica-64748B?style=for-the-badge" alt="Documentación técnica">

  <p>
    <a href="#-descripci%C3%B3n">Descripción</a> ·
    <a href="#-arquitectura">Arquitectura</a> ·
    <a href="#-salidas-del-sistema">Salidas</a> ·
    <a href="#-repositorio">Repositorio</a> ·
    <a href="#-herramientas">Herramientas</a>
  </p>
</div>

---

## Descripción

Este repositorio reúne el desarrollo de una **fuente de alimentación multisalida**, realizado en el marco de la asignatura *Diseño y Prototipado Electrónico* del programa de Ingeniería Mecatrónica de la Universidad Tecnológica de Pereira.

El trabajo comprende el diseño electrónico, la captura de esquemáticos, el diseño de PCB y el desarrollo del modelo tridimensional del conjunto. También se conserva la documentación de referencia y los diagramas empleados durante el desarrollo.

El repositorio busca mantener la trazabilidad entre los requerimientos, las decisiones de diseño, los archivos de ingeniería y la documentación del sistema.

## Arquitectura

La arquitectura funcional documentada contempla una etapa de entrada y acondicionamiento de energía, seguida por las ramas de conversión y regulación necesarias para obtener las salidas DC.

<div align="center">
  <img src="Documentaci%C3%B3n/HBLD/HBLD_Power_supply.jpg" alt="Diagrama de bloques de la fuente multisalida" width="820">
  <br>
  <sub>Diagrama funcional del sistema. El archivo editable se encuentra en <a href="Documentaci%C3%B3n/HBLD/HBLD_Power_supply.drawio">diagrams.net</a>.</sub>
</div>

Para consultar la distribución de potencia, revisa también el [Electrical power tree](Documentaci%C3%B3n/HBLD/Electrical%20power%20tree.jpg).

## Salidas del sistema

La documentación actual del proyecto registra las siguientes salidas:

| Canal | Tensión indicada | Corriente máxima indicada |
|:--|:--:|--:|
| Salida positiva 1 | +12 V DC | 5 A |
| Salida positiva 2 | +5 V DC | 5 A |
| Salida positiva 3 | +3.3 V DC | 3 A |
| Salida negativa | −12 V DC | 1 A |
| Salida ajustable | 1.25–15 V DC | 3 A |

> **Nota de ingeniería:** estos valores se reproducen de la descripción actual del proyecto. La capacidad simultánea de las salidas, la potencia total, las tolerancias y los límites definitivos deben confirmarse contra la revisión liberada del diseño y sus pruebas. Esta tabla no constituye por sí sola una especificación validada.

## Estado del desarrollo

El repositorio contiene archivos de diseño en Altium Designer y un modelo 3D del conjunto. La disponibilidad de archivos CAD no equivale a la validación del equipo físico.

El estado de fabricación, puesta en marcha y ensayos eléctricos y térmicos debe registrarse con evidencia y resultados medidos antes de declarar el sistema validado.

## Repositorio

| Directorio | Contenido |
|:--|:--|
| [Documentación](Documentaci%C3%B3n/README.md) | Requerimientos, diagramas, hojas de datos y documentación técnica |
| [Documentación / HBLD](Documentaci%C3%B3n/HBLD/) | Diagramas funcionales y distribución de potencia |
| [Documentación / DataSheets](Documentaci%C3%B3n/DataSheets/) | Hojas de datos de componentes recopiladas |
| [Documentación / Requerimientos](Documentaci%C3%B3n/Requerimientos%20del%20Proyecto/) | Documentos de especificaciones, requisitos y restricciones |
| [Documentación / User Manual](Documentaci%C3%B3n/User_Manual/) | Espacio de trabajo para el manual de usuario |
| [PCB](PCB/) | Proyecto de diseño electrónico desarrollado en Altium Designer |
| [Modelo 3D](Modelo_3D/) | Modelo tridimensional, exportación STL e imagen de presentación |

## Herramientas

| Herramienta | Aplicación |
|:--|:--|
| **Altium Designer** | Esquemáticos, bibliotecas y diseño de PCB |
| **diagrams.net** | Diagramas de bloques y arquitectura eléctrica |
| **Saturn PCB Toolkit** | Estimaciones de pistas, corriente, caída de tensión e impedancia |
| **DigiKey / LCSC** | Consulta de referencias y componentes comerciales |
| **Hojas de datos oficiales** | Verificación de características y límites de los componentes |

## Criterios de ingeniería y documentación

- Mantener identificadas las revisiones de esquemáticos, PCB y documentos.
- Verificar los parámetros críticos con hojas de datos oficiales del fabricante.
- Diferenciar valores nominales, límites máximos, valores típicos y supuestos.
- Registrar los cálculos y sus condiciones de peor caso.
- Documentar las pruebas con instrumentos, configuración, condiciones y resultados.
- No declarar una etapa como validada sin evidencia verificable.

## Autor

**Henry Yesith Pabón Chapid**  
Ingeniería Mecatrónica  
Universidad Tecnológica de Pereira  
Pereira, Colombia · 2026

---

<div align="center">
  <sub>Proyecto académico · Diseño y Prototipado Electrónico · Diseño de PCB</sub>
</div>
