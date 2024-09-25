Se separan los diagramas según la entrega (Hito) en que se realizaron, a su vez se hace el vinculo para acceder a estas de forma directa. 

**Se enumeran acá los vínculos a las historias de usuario a las que hacen referencia.**
* ### Segunda entrega:
1. [Paso de requerimientos.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/1#issue-2541314658)

![Diagrama secuencia - HU 1](https://github.com/user-attachments/assets/15d5d354-3ae3-4f45-bbab-d4d85cd7f7c4)

A modo de aclaración, se considerara un controlador de requerimientos con el fin de evitar problemas con los inputs. Verificando así los mismos, velando por que solo se registre información correcta en la base de datos(Información para futuros boletines). A futuro no se descarta que el controlador funcione como herramienta para formatear igualmente los inputs correctos.

2. [Inicio de sesión usuario FIA.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/2#issue-2541316364)

![Diagrama secuencia - HU 2](https://github.com/user-attachments/assets/da59e3af-5a38-4f20-811c-70f0ce74ba7d)

Siendo la componente de gestión de usuario la encargada de interactuar con la base de datos de usuario de la FIA. De esta forma se aprovechan de usar las mismas credenciales de inicio de sesión que en su sistema interno. Este mediante métodos será capaz de determinar si los datos ingresados corresponden a los de algún usuario de la organización misma. 

3. [Acceso usuario externo.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/3#issue-2541333106)

![Diagrama secuencia - HU 3](https://github.com/user-attachments/assets/d3e68635-7880-4975-8300-18cf00cac294)

Se agrega la componente de gestión de contenido para así aplicar filtros e interactuar con la base de datos que contiene los boletines disponibles para el publico general. Esta permite hacer de intermediario y no incluir las operaciones directamente en la interfaz, al externalizarla solo se obtienen datos desde la interfaz (en este caso los filtros para realizar la búsqueda de boletines).