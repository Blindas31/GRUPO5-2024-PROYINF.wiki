  * ### Objetivos y criterios de éxito
El objetivo es automatizar la generación de un boletín con el fin de reducir tiempo, según ciertas fuentes y un formato dado.  

Como grupo establecimos como éxito el cumplir con esa disminución de tiempo teniendo como referencia el tiempo actual de generación del mismo (Cerca de 3 meses). También se estableció el cumplimiento de cierto estándar de calidad en la solución, garantizando así que la misma sea fiable. Se asume que la automatización de este proceso significara una reducción de costos en la organización, por lo que también será tomado como un criterio de éxito.

* ### Actores relevantes y diagrama de contexto
Los actores principales del entorno:
1. FIA: interacción por parte de un usuario de la FIA, requiriere la creación de un boletín en particular.
2. Sistema: Manejo de la información por detrás, encargado de llevar a cabo la tarea y comunicar todas las partes.
3. Banco de fuentes: Almacena todas las fuentes de interés a las cuales se puede consultar información.
4. Usuario externo: Usuario que podría ser externo a la FIA, puede ver todos los boletines aprobados previamente.
 
El sistema incorporaría una IA de selección de fuentes la cual recibe todas las fuentes y filtra según los requerimientos dados. Selecciona cierta cantidad de fuentes que posteriormente se agregaran al boletín. También una IA para la generación del archivo la que recibe las fuentes seleccionadas por la otra IA y los requerimientos del usuario. A partir de esto genera el boletín según el formato estándar. 



Gráficamente las relaciones quedarían de la forma:

![diagrama de contexto_nuevo](https://github.com/user-attachments/assets/9bc05755-225d-4205-aee5-8bd42106d94d)

* ### Modelo de dominio

![modelo de dominio_nuevo](https://github.com/user-attachments/assets/f7c7520b-e934-4975-af78-624fb660a169)

* ### Evidencia proyecto base

Por ahora, solamente se planificó el repositorio como evidencia del la planificación del proyecto.
