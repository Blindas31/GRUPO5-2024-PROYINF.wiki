Se separan los servicios según la entrega (Hito) en que se realizaron.
* ### Cuarta entrega:
Para esta entrega se priorizo el formato a la hora de guardar los requerimientos en la base de datos. Para esto se empleo la plataforma [Make](https://www.make.com/en), la cual permitió manejar el flujo de datos y uso de mas de una API.
En este caso se empleo la API de ChatGPT (gpt-4o-mini), la cual a partir de un prompt predeterminado y los datos que se buscan ingresar en la base de datos buscara crear un json en texto plano el cual posteriormente se formateara dentro del flujo, para posteriormente ser enviados al Back con el formato correspondiente. 
![image](https://github.com/user-attachments/assets/ccbf7c63-6cf8-4e1a-a793-f6e1fd92897b)
Explicación de módulos:

  1. **Webhooks:** Recibe a través de una API la siguiente data(recogida previamente en el back):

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
    "Descripcion": Descripción en un formato mas ordenado para ingresar a la BD
    }

Lo que se espera en este paso
  3. **Json:**
  4. **Http:**