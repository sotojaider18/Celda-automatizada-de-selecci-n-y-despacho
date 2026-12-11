# Celda automatizada de clasificación y despacho

Proyecto académico de automatización industrial desarrollado con un PLC Schneider Electric Modicon M340 y una planta virtual en Factory I/O. La celda clasifica piezas verdes y azules mediante un sensor de visión y coordina el transporte y la manipulación para su despacho.

## Archivos del proyecto

| Archivo | Uso |
|---|---|
| [Control de la celda en Unity Pro](plc/Control_celda_Modicon_M340.stu) | Proyecto del PLC. Los metadatos identifican Unity Pro XL 13 y la CPU BMX P34 2020. |
| [Escena de la celda en Factory I/O](simulacion/Celda_clasificacion_y_despacho.factoryio) | Planta virtual guardada en Factory I/O 2.5.2. |

La escena contiene transportadores de banda y rodillos, una mesa giratoria, un empujador y un manipulador de dos ejes. Siete sensores fotoeléctricos y un sensor de visión forman parte del sistema de detección. El tablero incluye pulsadores de arranque, parada y rearme, además de una parada de emergencia.

## Cómo explorar el proyecto

1. Descarga el repositorio y abre la escena en Factory I/O para recorrer la celda e identificar sensores y actuadores.
2. Abre el archivo STU en una instalación compatible de Unity Pro XL. Revisa la configuración del bastidor, la secuencia SFC y las variables de las bandas de entrada y salida.
3. Para reproducir la simulación integrada, comprueba en ambos programas el controlador de comunicaciones y la asignación de entradas y salidas de tu entorno.

## Verificación de los archivos

La comprobación de integridad de todas las entradas del STU finalizó correctamente. En su interior se identificaron las bases de datos de programa y variables, la configuración del M340 y código generado para acciones y transiciones SFC. Entre los símbolos del proyecto figuran `BANDAAZULIN`, `BANDAVERDEIN` y `BANDASALIDA`.

La revisión para esta publicación se realizó mediante inspección de los archivos. La apertura y recompilación en Unity Pro y la ejecución conjunta con Factory I/O quedan pendientes.
