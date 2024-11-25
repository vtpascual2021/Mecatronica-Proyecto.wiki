# Hardware

El diseño hardware final del robot es el siguiente:

**INSERTAR IMAGEN**

Para poder llegar a este resultado se han usado unos componentes específicos, los cuales se detallan en esta wiki, así como cómo montarlo.

## Componentes

> **NOTA**: Para facilitar la obtención de algunos de los materiales, hemos utilizado el *Elegoo Smart Robot Car Kit v4.0* (que se puede encontrar en el siguiente [enlace](https://eu.elegoo.com/products/elegoo-smart-robot-car-kit-v-4-0)).

### Lista de Componentes

- **Placa Arduino UNO**: Controlador principal para el robot, encargado de ejecutar el código y gestionar las entradas y salidas.
- **IO Expansion Board**: Permite una conexión más sencilla y ordenada de todos los componentes al Arduino UNO.
- **Batería**: Fuente de alimentación para todos los componentes eléctricos del robot.
- **Receptor Flysky**: Compatible con el transmisor Flysky, proporciona control remoto inalámbrico.
  - ![Receptor Flysky](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/receptorFlySky.png)
- **Cámara y transmisor FPV**: Proporciona una vista en primera persona (FPV) en tiempo real, ideal para monitorear el entorno del robot.
  - ![Cámara FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/camara_fpv.jpeg)
- **Gafas FPV**: Permiten visualizar el entorno capturado por la cámara FPV en tiempo real.
  - ![Gafas FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/gafas_fpv.jpeg)
- **Controlador FPV**: Mando que permite el control preciso del robot y acceso a las funciones del sistema.
  - ![Mando FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/mando_fpv.jpeg)
- **(Micro) Bomba de agua**: Usada para el sistema de manejo de líquidos del robot.
  - ![Bomba de Agua](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/BombaAgua.png)
- **2 Servo Motores**: Permiten movimientos precisos, como la dirección o el control de sistemas adicionales.
- **Orugas y chasis personalizado**: Proporcionan tracción y soporte para diferentes tipos de terrenos.

### Montaje del Robot

Una vez que se tienen todos los componentes, el primer paso es construir un chasis que pueda sujetarlos. Además, para proporcionar movimiento al robot, se decidió usar orugas, ya que permiten un desplazamiento eficiente en una gran variedad de terrenos, incluso en condiciones desfavorables.

Tras investigar en internet, encontramos el siguiente [diseño de chasis](https://www.thingiverse.com/thing:1453284), que se ajusta bastante a nuestra idea original del proyecto. Usando la herramienta **FreeCAD**, realizamos modificaciones al diseño para adaptarlo a nuestras necesidades, y también diseñamos algunas piezas adicionales.

1. **Diseño del chasis**: 
   - Descargar y editar el modelo 3D original desde Thingiverse.
   - Ajustar dimensiones para integrar todos los componentes.
   - Diseñar las piezas nuevas necesarias usando FreeCAD.

2. **Orugas**:
   - Material resistente para soportar diferentes terrenos.
   - Sistema de sujeción adecuado para facilitar el montaje y mantenimiento.

**INSERTAR IMAGEN DEL ROBOT MONTADO EN FREECAD**

### Personalización de Piezas

- **Pieza modificada del diseño original**:
  - Se ajustaron dimensiones para alojar mejor el sistema de batería y la cámara FPV.
  - Se añadió un soporte extra para la bomba de agua.

**INSERTAR IMAGEN DE LA PIEZA MODIFICADA**

- **Pieza completamente nueva**:
  - Diseñada para alojar el sistema de control remoto (Receptor Flysky).
  - Compatible con el chasis modificado.

**INSERTAR IMAGEN DE LA PIEZA NUEVA**

---

## Hardware para la Bomba de Agua

El sistema de la bomba de agua incluye los siguientes componentes:

- **Manguera de agua**: Tubo flexible para transportar el agua. 
  - [Enlace al producto](https://es.aliexpress.com/item/1005007416493842.html?dp=670e870204e22097e13e2357&cn=ah&aff_fcid=6a3d94f071ef44c3b9879525c956dade-1732532941062-06637-_AnTGXs&tt=CPS_NORMAL&aff_fsk=_AnTGXs&aff_platform=portals-tool&sk=_AnTGXs&aff_trace_key=6a3d94f071ef44c3b9879525c956dade-1732532941062-06637-_AnTGXs&terminal_id=dc75da4f9f8d495c9093020f5cf92c9f&afSmartRedirect=y)

  - ![Manguera de Agua](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/manguera.png)

- **Bomba de agua**: Componente eléctrico encargado de mover el agua.

  - [Enlace al producto](https://es.aliexpress.com/item/1005007416493842.html?dp=670e870204e22097e13e2357&cn=ah&aff_fcid=6a3d94f071ef44c3b9879525c956dade-1732532941062-06637-_AnTGXs&tt=CPS_NORMAL&aff_fsk=_AnTGXs&aff_platform=portals-tool&sk=_AnTGXs&aff_trace_key=6a3d94f071ef44c3b9879525c956dade-1732532941062-06637-_AnTGXs&terminal_id=dc75da4f9f8d495c9093020f5cf92c9f&afSmartRedirect=y)

  - ![Bomba de Agua](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/BombaAgua.png)

### Especificaciones

- Bomba de bajo consumo y alto rendimiento.
- Sistema de mangueras de 5 mm de diámetro interno, resistente y flexible.

---

## Receptor Flysky

Para el control remoto, se utilizó un receptor **FS-iA6 Flysky**, compatible con el transmisor Flysky FS-i6. Este receptor cuenta con 6 canales y antenas dobles para una mejor recepción.

- **Receptor Flysky FS-iA6**: [Enlace al producto](https://es.aliexpress.com/item/1005006134347631.html?spm=a2g0o.order_list.order_list_main.11.21ef194dMDfBrw&gatewayAdapt=glo2esp)
- ![Receptor Flysky](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/receptorFlySky.png)


## Sistema FPV

El sistema FPV (First Person View) del robot incluye una cámara, un transmisor y un conjunto de gafas para la visualización en tiempo real:

1. **Cámara FPV**:
   - Captura el entorno en tiempo real.
   - Incluye un transmisor de señal inalámbrico.
   - ![Cámara FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/camara_fpv.jpeg)

2. **Gafas FPV**:
   - Reciben la señal de video y permiten visualizar el entorno como si estuvieras dentro del robot.
   - Compatibles con múltiples frecuencias FPV.
   - ![Gafas FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/gafas_fpv.jpeg)

3. **Controlador FPV**:
   - Permite manejar los movimientos del robot y controlar las funciones del sistema.
   - ![Mando FPV](https://github.com/vtpascual2021/Mecatronica-Proyecto/blob/main/figures/mando_fpv.jpeg)

---

## Conclusión

El diseño final del robot combina componentes de calidad y modificaciones personalizadas para adaptarse a nuestro objetivo principal: un prototipo funcional capaz de desplazarse en terrenos variados y realizar tareas específicas, como la manipulación de líquidos mediante la bomba de agua. Adicionalmente, el sistema FPV integrado proporciona una experiencia inmersiva y una mejor operatividad en tiempo real. La documentación incluye enlaces a los materiales, planos de diseño y especificaciones técnicas para facilitar su replicación.
