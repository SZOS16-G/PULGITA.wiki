 # Impresora CNC de Bajo Coste

## Objetivo del proyecto: 
Diseñar y construir una impresora CNC accesible para uso doméstico o educativo, capaz de realizar tareas como fresado, perforado o impresión de placas PCB.

![alt](url)
Las máquinas CNC industriales son costosas y complejas. Este proyecto busca democratizar el acceso a la fabricación digital mediante una versión compacta y económica.
![alt](https://http2.mlstatic.com/D_NQ_NP_990060-CBT50855745149_072022-O.webp)

Diseño mecánico:  
- Se modelaron las piezas con software CAD (como PTC Creo Parametric).  
- Algunas piezas se imprimieron en 3D, mientras que otras (más exigentes) se fabricaron en aluminio o metacrilato.  
- Se realizó un ensamblaje virtual para detectar interferencias y optimizar el diseño.
Sistema electrónico: 
- Se utilizaron controladores comerciales para motores paso a paso.  
- El circuito se integró en una placa PCB para simplificar conexiones.  
- Se empleó Arduino y software como GRBL y Universal G-Code Sender para controlar la máquina.

Software de control:
- Inkscape para diseño vectorial.  
- GRBL para interpretar el código G.  
- Arduino como interfaz entre el software y los motores.

Resultados:  
Se logró construir un prototipo funcional que permite realizar tareas básicas de mecanizado con buena precisión. El sistema es modular, económico y fácil de replicar.


