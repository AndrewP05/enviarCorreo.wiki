## Aplicativo para enviar correos
[Aplicativo](https://github.com/AndrewP05/enviarCorreo/blob/main/dist/enviarCorreo.jar) que envía correos exclusivamente al dominio **@ucentral.edu.co**, compuesto por los siguientes campos: Correo electrónico del destinatario, asunto, mensaje y archivos adjuntos (pdf, png, jpg) si se requieren. 
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| JDK | 13 o superior |
| [JavaMail](https://github.com/AndrewP05/enviarCorreo/tree/main/dist/lib) | 1.6.2 o superior |

# **Sistemas Distribuidos**  

## **Integrantes**  
- **Brian Alexander Amezquita Parada**  
- **Andres Santiago Puentes Munevar**  

### **Profesor:**  
**Giovanny Alexander Briceño Riveros**  

📍 **Bogotá, 2025**  

---

## **APP PARA EL ENVÍO DE CORREOS ELECTRÓNICOS**  

Esta aplicación permite el envío de correos electrónicos utilizando JavaMail API, con restricciones de dominio y validación de archivos adjuntos. El programa sigue el **patrón de diseño MVC (Modelo-Vista-Controlador)**, asegurando una separación clara entre la lógica de negocio, la interfaz de usuario y la gestión de datos.  

## **Instrucciones para Descargar y Ejecutar el Programa en NetBeans Apache IDE 24**  

### **1️⃣ Descargar NetBeans Apache IDE 24**  
Si aún no tienes NetBeans instalado, sigue estos pasos:  
1. Descarga NetBeans Apache 24 desde la página oficial:  
   - [https://netbeans.apache.org/download/index.html](https://netbeans.apache.org/download/index.html)  
2. Instala NetBeans siguiendo las instrucciones según tu sistema operativo.  
3. Asegúrate de tener configurado **JDK 17 o superior**.  

### **2️⃣ Clonar el Repositorio**  
1. Abre la terminal o Git Bash y ejecuta:  
   ```bash
   git clone [URL_DEL_REPOSITORIO]
   ```
2. Abre NetBeans y selecciona **"Abrir Proyecto"**.  
3. Navega hasta la carpeta donde clonaste el repositorio y ábrelo.  

### **3️⃣ Configurar Dependencias**  
- La aplicación usa **JavaMail API**. Asegúrate de agregar las librerías necesarias en NetBeans:  
  1. Haz clic derecho en el proyecto.  
  2. Selecciona **"Propiedades" > "Bibliotecas"**.  
  3. Agrega los archivos `.jar` de **JavaMail** y **Java Activation Framework (JAF)**.  

### **4️⃣ Ejecutar la Aplicación**  
1. En el panel de NetBeans, selecciona `Main.java` como clase principal.  
2. Presiona **"Run" (F6)** o haz clic en el botón de **Ejecutar**.  
3. Aparecerá el menú de la aplicación, donde puedes ingresar datos y enviar correos.  

---

## **Pruebas y Validaciones**  
🔹 **Restricciones Implementadas:**  
✅ Solo se pueden enviar correos al dominio `@ucentral.edu.co`.  
✅ Se permite adjuntar archivos solo en formato **PNG, JPG y PDF**.  
✅ El tamaño máximo del archivo adjunto es de **5MB**.  
✅ Se genera un mensaje de éxito o error según el resultado del envío.  

🔹 **Casos de Prueba:**  
- Enviar un correo con datos correctos ✅  
- Intentar enviar un correo fuera del dominio ❌  
- Adjuntar un archivo mayor a 5MB ❌  
- Adjuntar un archivo con formato inválido ❌  

---
