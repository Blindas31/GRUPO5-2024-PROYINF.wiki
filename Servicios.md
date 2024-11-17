* ### Externos:
Se priorizo el formato a la hora de guardar los requerimientos en la base de datos. Para esto se empleo la plataforma [Make](https://www.make.com/en), la cual permitió manejar el flujo de datos y uso de mas de una API.
En este caso se empleo la API de ChatGPT (gpt-4o-mini), la cual a partir de un prompt predeterminado y los datos que se buscan ingresar en la base de datos buscara crear un json en texto plano el cual posteriormente se formateara dentro del flujo, para posteriormente ser enviados al Back con el formato correspondiente. 
![image](https://github.com/user-attachments/assets/ccbf7c63-6cf8-4e1a-a793-f6e1fd92897b)
La [versión previa](https://github.com/Blindas31/GRUPO5-2024-PROYINF/blob/03d55c7f29d68cda34cee6d5a5f5cc90445e075b/ManejoAPI-H4.json) de la misma se subió a modo de registro de avance histórico (se puede revisar importando el archivo a la plataforma mencionada).
Explicación de módulos:

  1. **Webhooks:** Recibe a través de una API la siguiente data (recogida previamente en el back):

    {
    "Regiones": Regiones ingresadas,
    "Objetivo": Objetivo ingresado,
    "Descripcion": Descripción ingresada,
    "Url": Url donde se volverá a enviar la data a través de un método POST
    }

  2. **OpenAI(ChatGPT):** La presente data se combina con el prompt y se envía a la API de chatGPT, la cual retorna un json en formato texto plano de la siguiente forma:

    {
    "Regiones-nuevo": Regiones ingresadas según un formato de fácil lectura,
    "Objetivo-nuevo": Objetivo en un formato mas ordenado para ingresar a la BD,
    "Descripción-nuevo": Descripción en un formato mas ordenado para ingresar a la BD
    }

Lo que se espera en este paso es que si el usuario paso ciudades en especifico o zonas en formato numerado, pasarlas al formato por nombre y si es mas de una se separen por "-". En caso de la descripción y objetivos si se encuentran desordenados(Por ejemplo el objetivo esta mal puesto pero se menciona en la descripción este paso lo ordena y lo pone en su sitio priorizando el orden de la base de datos). En caso de que falte información o sea errada(Por ejemplo se pone una ciudad de otro país) se pondrá un flag indicado con un 0, lo que permitirá evitar la posterior inserción en la base de datos y notificarle la usuario de la FIA que vuelva a formular el requerimiento, mencionándole la componente errónea.

  3. **Json:** Recibirá el json en formato texto plano que retorna el paso anterior para convertirlo en un json "real", para posteriormente enviar dicha información al back.

  4. **Http:** Envía el json a la URL enviada inicialmente a partir de un método POST, lo cual permitirá recibir en el back los datos en el formato esperado.

* ### Internos:
1. **Servicio de requerimientos:** Microservicio al cual se le asignan todas las tareas relacionadas al manejo requerimientos
   1. Ingreso de requerimientos:
   2. Modificación de requerimientos:
   3. Eliminación de requerimientos:
   4. Consulta de requerimientos:
2. **Servicio de boletines:** Microservicio al cual se le asignan todas las tareas relacionadas al manejo de boletines
   1. Ingreso de boletines:
   2. Modificación de boletines:
   3. Eliminación de boletines:
   4. Consulta de boletines: