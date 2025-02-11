# Resultados y Pruebas del Sistema de Envío de Correos

## Introducción
Este documento detalla las pruebas realizadas al sistema de envío de correos electrónicos desarrollado con el patrón de diseño MVC. Se validaron distintos escenarios para garantizar la funcionalidad y robustez del sistema.

---

## Pruebas Realizadas

### 1. Envío Exitoso de Correo
**Descripción:** Verificar que un correo se envía correctamente cuando se ingresan los datos válidos.

**Pasos:**
1. Ingresar un destinatario con dominio `@ucentral.edu.co`.
2. Especificar un asunto y un mensaje.
3. No adjuntar ningún archivo.
4. Enviar el correo.

**Resultado esperado:** El sistema muestra el mensaje `Correo enviado con éxito a destinatario@ucentral.edu.co`.
![image](https://github.com/user-attachments/assets/d3f29a3e-10f0-4ddd-aa26-6997863d8ae4)

---

### 2. Restricción de Dominio
**Descripción:** Asegurar que solo se puedan enviar correos al dominio `@ucentral.edu.co`.

**Pasos:**
1. Ingresar un destinatario con un dominio diferente, por ejemplo, `usuario@gmail.com`.
2. Especificar un asunto y un mensaje.
3. Intentar enviar el correo.

**Resultado esperado:** El sistema muestra el mensaje de error `Error: Solo se pueden enviar correos al dominio ucentral.edu.co.` y no permite el envío.

---

### 3. Envío con Archivo Adjunto Válido
**Descripción:** Verificar el envío exitoso de un correo con un archivo adjunto de tamaño y formato permitidos.

**Pasos:**
1. Ingresar un destinatario válido.
2. Especificar un asunto y un mensaje.
3. Adjuntar un archivo en formato `PNG`, `JPG` o `PDF` de menos de 5 MB.
4. Enviar el correo.

**Resultado esperado:** El sistema muestra el mensaje `Correo enviado con éxito a destinatario@ucentral.edu.co` y el destinatario recibe el correo con el archivo adjunto.

---

### 4. Restricción de Tamaño del Archivo Adjunto
**Descripción:** Verificar que el sistema rechaza archivos adjuntos mayores a 5 MB.

**Pasos:**
1. Ingresar un destinatario válido.
2. Especificar un asunto y un mensaje.
3. Adjuntar un archivo mayor a 5 MB.
4. Intentar enviar el correo.

**Resultado esperado:** El sistema muestra el mensaje `Error: El archivo no puede ser mayor a 5 MB.` y no permite el envío.

---

### 5. Restricción de Formato de Archivo Adjunto
**Descripción:** Verificar que el sistema solo permite archivos en formato `PNG`, `JPG` o `PDF`.

**Pasos:**
1. Ingresar un destinatario válido.
2. Especificar un asunto y un mensaje.
3. Adjuntar un archivo en formato `DOCX`, `EXE` u otro formato no permitido.
4. Intentar enviar el correo.

**Resultado esperado:** El sistema muestra el mensaje `Error: Solo se permiten archivos con extensiones PNG, JPG y PDF.` y no permite el envío.

---

### 6. Manejo de Errores en la Conexión SMTP
**Descripción:** Verificar el comportamiento del sistema ante errores en la conexión SMTP.

**Pasos:**
1. Ingresar datos correctos en el formulario.
2. Deshabilitar la conexión a Internet o ingresar credenciales incorrectas.
3. Intentar enviar el correo.

**Resultado esperado:** El sistema muestra un mensaje de error con información sobre la falla en la conexión SMTP.

---

## Conclusión
El sistema cumple con los requerimientos de funcionalidad y seguridad, restringiendo los dominios permitidos, validando el tamaño y formato de los archivos adjuntos, y manejando errores en la conexión SMTP. Se recomienda futuras mejoras en la interfaz de usuario y optimización en el manejo de excepciones.

---

