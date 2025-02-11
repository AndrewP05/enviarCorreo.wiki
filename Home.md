## Aplicativo para enviar correos
Aplicativo que envía correos exclusivamente al dominio **@ucentral.edu.co**, compuesto por los siguientes campos: Correo electrónico del destinatario, asunto, mensaje y archivos adjuntos (pdf, png, jpg) si se requieren. 
## Herramientas 
| Requerimientos | Versión |
| ------------- | ------------- |
| JDK | 13 o superior |
| JavaMail | 1.6.2 o superior |

Instrucciones para Descargar y Ejecutar el Programa en NetBeans Apache IDE 24
1️⃣ Descargar NetBeans Apache IDE 24
Si aún no tienes NetBeans instalado, sigue estos pasos:

Descarga NetBeans Apache 24 desde la página oficial:
https://netbeans.apache.org/download/index.html
Instala NetBeans siguiendo las instrucciones según tu sistema operativo.
Asegúrate de tener configurado JDK 17 o superior.
2️⃣ Clonar el Repositorio
Abre la terminal o Git Bash y ejecuta:
bash
Copiar
Editar
git clone [URL_DEL_REPOSITORIO]
Abre NetBeans y selecciona "Abrir Proyecto".
Navega hasta la carpeta donde clonaste el repositorio y ábrelo.
3️⃣ Configurar Dependencias
La aplicación usa JavaMail API. Asegúrate de agregar las librerías necesarias en NetBeans:
Haz clic derecho en el proyecto.
Selecciona "Propiedades" > "Bibliotecas".
Agrega los archivos .jar de JavaMail y Java Activation Framework (JAF).
4️⃣ Ejecutar la Aplicación
En el panel de NetBeans, selecciona Main.java como clase principal.
Presiona "Run" (F6) o haz clic en el botón de Ejecutar.
Aparecerá el menú de la aplicación, donde puedes ingresar datos y enviar correos.
Pruebas y Validaciones
🔹 Restricciones Implementadas:
✅ Solo se pueden enviar correos al dominio @ucentral.edu.co.
✅ Se permite adjuntar archivos solo en formato PNG, JPG y PDF.
✅ El tamaño máximo del archivo adjunto es de 5MB.
✅ Se genera un mensaje de éxito o error según el resultado del envío.

🔹 Casos de Prueba:

Enviar un correo con datos correctos ✅
Intentar enviar un correo fuera del dominio ❌
Adjuntar un archivo mayor a 5MB ❌
Adjuntar un archivo con formato inválido ❌
