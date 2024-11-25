# Diseño en FreeCAD

En este apartado se detalla el diseño y las modificaciones realizadas en FreeCAD para adaptar las piezas al proyecto del robot. Esto incluye los cambios en las dimensiones, soporte para nuevos componentes, y las acotaciones necesarias para el montaje.

## Chasis del Robot

El chasis del robot fue diseñado y modificado en FreeCAD a partir de un modelo base encontrado en [Thingiverse](https://www.thingiverse.com/thing:1453284). Las principales modificaciones realizadas incluyen:

1. Ajuste de dimensiones para acomodar los nuevos componentes, como la bomba de agua, la cámara FPV, y los servomotores.
2. Creación de piezas adicionales para mejorar la rigidez estructural y soporte del chasis.
3. Optimización para la integración con las orugas.

### Visualización del Diseño en FreeCAD

A continuación, se presentan imágenes del diseño en FreeCAD mostrando el chasis y sus modificaciones:

- **Detalle de las orugas ensambladas**:
  ![Orugas](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/orugas.png)


- **Vista del diseño base con las orugas ensambladas**:
  ![Base del Chasis con Orugas](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/base_orugas.png)

- **Piezas laterales del chasis**:

  ![Enlace Lados](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/enlaze_lados.png)

---

## Modificaciones Realizadas

### Soporte para la Cámara FPV

Se añadió un soporte específico para la cámara FPV, que fue diseñado desde cero en FreeCAD. Este soporte incluye:

- Un ajuste que permite girar la cámara dentro de un rango definido.
- Espacio suficiente para los cables de conexión al transmisor FPV.

### Ajuste para la Bomba de Agua

La estructura del chasis fue modificada para incluir un alojamiento seguro para la bomba de agua. Esto incluyó:

- Cambios en el grosor y la posición de las paredes internas del chasis.
- Adición de puntos de sujeción para la manguera de agua y la bomba.

### Optimización de las Orugas

Las orugas fueron redimensionadas y adaptadas para mejorar su funcionalidad en terrenos irregulares. Las modificaciones incluyen:

- Cambios en el número de eslabones para mejorar la tracción.
- Ajuste en la tensión de las orugas para minimizar el desgaste.

---

## Acotaciones y Piezas Individuales

A continuación, se presenta un listado de las piezas modificadas o diseñadas desde cero en FreeCAD junto con sus acotaciones principales:

1. **Pieza lateral del chasis**:
   - Material: PLA.
   - Dimensiones: 120 x 45 x 15 mm.

2. **Soporte de bomba de agua**:
   - Material: ABS.
   - Espesor: 2 mm.
   - Compatibilidad con bomba de agua estándar.

3. **Enlace lateral para orugas**:
   - Material: PLA reforzado.
   - Dimensiones: 95 x 35 x 10 mm.

---

## Descarga de Archivos

Los archivos editables y finales del diseño en FreeCAD están disponibles en el repositorio del proyecto:

- [Archivos FreeCAD en GitHub](https://github.com/vtpascual2021/Mecatronica-Proyecto/tree/main/freecad)

Con este diseño y las modificaciones realizadas, se garantiza una estructura funcional y adaptable para el robot, optimizada para los componentes especificados.
