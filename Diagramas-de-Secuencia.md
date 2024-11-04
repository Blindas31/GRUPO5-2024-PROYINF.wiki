
**Se enumeran acá los vínculos a las historias de usuario a las que hacen referencia.**

1. [Paso de requerimientos.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/1#issue-2541314658)

![Diagrama secuencia - HU 1](https://github.com/user-attachments/assets/82ba752a-c118-4c9c-b672-1ae5650fbf83)

A modo de aclaración, se considerara un controlador de requerimientos con el fin de evitar problemas con los inputs. Verificando así los mismos, velando por que solo se registre información correcta en la base de datos(Información para futuros boletines). A futuro no se descarta que el controlador funcione como herramienta para formatear igualmente los inputs correctos.

2. [Inicio de sesión usuario FIA.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/2#issue-2541316364)

![Diagrama secuencia - HU 2](https://github.com/user-attachments/assets/2aae57c2-28a2-4fe2-b0c9-c73c482bd7a2)

Siendo la componente de gestión de usuario la encargada de interactuar con la base de datos de usuario de la FIA. De esta forma se aprovechan de usar las mismas credenciales de inicio de sesión que en su sistema interno. Este mediante métodos será capaz de determinar si los datos ingresados corresponden a los de algún usuario de la organización misma. 

3. [Acceso usuario externo.](https://github.com/Blindas31/GRUPO5-2024-PROYINF/issues/3#issue-2541333106)

![Diagrama secuencia - HU 3](https://github.com/user-attachments/assets/b0a2c3d0-f20f-40f9-b125-755fc5de50c0)

Se agrega la componente de gestión de contenido para así aplicar filtros e interactuar con la base de datos que contiene los boletines disponibles para el publico general. Esta permite hacer de intermediario y no incluir las operaciones directamente en la interfaz, al externalizarla solo se obtienen datos desde la interfaz (en este caso los filtros para realizar la búsqueda de boletines).