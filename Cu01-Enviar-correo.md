## Identificación

| Código | Información |
| ------------- | ------------- |
| Nombre | Enviar correo |
| Descripción | Enviar un correo exclusivamente al dominio **@ucentral.edu.co.** con los campos correo electrónico del destinatario "@ucentral.edu.co", asunto "puede estar vacío", mensaje "puede estar vacío", adjuntar archivo (PNG, JPG, PDF) no mayor a 5MB "puede no adjuntarse". El ingreso de los datos es por consola. |
| Datos de entrada | N/A |
| Datos de salida | N/A |
| Actor | Cliente |
| Requerimientos base | [Rq01](https://github.com/AndrewP05/enviarCorreo/wiki/Requerimientos) |
| Precondiciones | el correo electrónico del destinatario debe pertenecer al dominio @ucentral.edu.co |
| Postcondiciones | el correo llegara al destinatario si es una cuenta valida y esta creada |
| Autor | AndrewP05, Bri0714 – 08/02/2025 |

## Flujo

| Actor | Sistema |
| ------------- | ------------- |
| 1. Registrar los datos de entrada por la consola | 1.1. Validar que el correo electrónico pertenezca al dominio @ucentral.edu.co |
|  | 1.2. Validar que en caso de adjuntar archivos se admita la extensión (PNG, JPG, PDF)  |
|  | 1.3. Validar que en caso de adjuntar archivos el peso sea inferior a 5MB  |
| 2. Enviar correo |  |
|  | 2.1. Generar mensaje de envió exitoso del correo electrónico  |

## Excepciones

| Paso | Solución |
| ------------- | ------------- |
| 1. El correo no pertenece al dominio @ucentral.edu.co | 1,1. Generar mensaje de error: Solo se pueden enviar correos al dominio @ucentral.edu.co |
| 2. Los archivos adjuntos no son PNG, JPG, PDF | 2.1. Genera mensaje de error: Solo se permiten archivos con extensiones PNG, JPG y PDF |
| 3. Los archivos adjuntos pesan mas de 5MB | 3.1. Genera mensaje de error: Los archivos no pueden ser mayores a 5MB |
<img src="https://github.com/user-attachments/assets/d393afcf-84cb-4863-b159-38421f5f8f68" alt="image" style="display: block; margin: auto;">

## Diagrama de Casos de Uso

<img src="https://github.com/user-attachments/assets/d393afcf-84cb-4863-b159-38421f5f8f68" alt="image" style="display: block; margin: auto;">

