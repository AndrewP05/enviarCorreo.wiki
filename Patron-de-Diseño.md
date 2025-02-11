# Patrón de Diseño Modelo-Vista-Controlador (MVC)

## Introducción al Patrón MVC

El **Modelo-Vista-Controlador (MVC)** es un **patrón de diseño arquitectónico** ampliamente utilizado en el desarrollo de software para organizar el código de manera modular y mejorar su mantenimiento. Su principal objetivo es **separar la lógica de negocio, la interfaz de usuario y la gestión de eventos**, permitiendo que cada componente sea independiente y reutilizable.

### **Componentes del MVC**

1. **Modelo (Model)**  
   - Representa los datos y la lógica de negocio de la aplicación.
   - Gestiona el acceso a la base de datos o cualquier otro recurso de datos.
   - No debe contener lógica de presentación.

2. **Vista (View)**  
   - Se encarga de la presentación de los datos al usuario.
   - Recibe datos del modelo y los muestra de una manera comprensible.
   - No debe contener lógica de negocio.

3. **Controlador (Controller)**  
   - Actúa como intermediario entre la Vista y el Modelo.
   - Procesa las entradas del usuario y llama a los métodos apropiados del modelo.
   - Actualiza la vista en función de los cambios en el modelo.

### **Ventajas del Patrón MVC**
- **Separación de responsabilidades**, lo que facilita la mantenibilidad del código.
- **Reutilización de componentes**, permitiendo usar el mismo modelo con diferentes vistas.
- **Facilita las pruebas unitarias**, ya que cada componente puede probarse por separado.
- **Mejor organización del código**, reduciendo la complejidad y aumentando la escalabilidad.

---

# Implementación del MVC en la Aplicación de Enviar Correo

A continuación, se describe cómo se implementó el patrón **MVC** en la aplicación de envío de correos.

## **Modelo: `Correo.java`**

El **modelo** representa la entidad **Correo** con sus atributos: destinatario, remitente, asunto y mensaje.

```java
package Modelo;

public class Correo {
    private String destinatario;
    private String remitente;
    private String asunto;
    private String mensaje;

    public Correo(String destinatario, String remitente, String asunto, String mensaje) {
        this.destinatario = destinatario;
        this.remitente = remitente;
        this.asunto = asunto;
        this.mensaje = mensaje;
    }

    public String getDestinatario() {
        return destinatario;
    }

    public String getRemitente() {
        return remitente;
    }

    public String getAsunto() {
        return asunto;
    }

    public String getMensaje() {
        return mensaje;
    }
}
```

📌 **Función en el MVC:**
- Define los atributos del correo y proporciona métodos de acceso (getters).
- No maneja lógica de presentación ni de envío de correos.

---

## **Vista: `Main.java`**

La **vista** actúa como la interfaz de usuario, permitiendo al usuario ingresar los datos del correo a través de la consola.

```java
package Vista;

import Controlador.CorreoControlador;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        CorreoControlador controlador = new CorreoControlador();
        Scanner scanner = new Scanner(System.in);
        int opcion;

        do {
            System.out.println("\nMenu:");
            System.out.println("1. Enviar correo");
            System.out.println("2. Salir");
            System.out.print("Seleccione una opcion: ");
            opcion = scanner.nextInt();
            scanner.nextLine();

            switch (opcion) {
                case 1:
                    System.out.print("Ingrese el destinatario (@ucentral.edu.co): ");
                    String destinatario = scanner.nextLine();

                    System.out.print("Ingrese el asunto: ");
                    String asunto = scanner.nextLine();
                    System.out.print("Ingrese el mensaje: ");
                    String mensaje = scanner.nextLine();

                    System.out.print("Ingrese la ruta del archivo adjunto (deje en blanco si no desea adjuntar): ");
                    String rutaArchivo = scanner.nextLine();

                    controlador.enviarCorreo(destinatario, asunto, mensaje, rutaArchivo);
                    break;
                case 2:
                    System.out.println("Saliendo...");
                    break;
                default:
                    System.out.println("Opcion no valida. Intente nuevamente.");
            }
        } while (opcion != 2);

        scanner.close();
    }
}
```

📌 **Función en el MVC:**
- Recoge la entrada del usuario y la pasa al controlador.
- No maneja la lógica de negocio ni el envío de correos.

---

## **Controlador: `CorreoControlador.java`**

El **controlador** maneja la lógica de envío del correo usando la API de **JavaMail**.

```java
package Controlador;

import Modelo.Correo;
import java.util.Properties;
import javax.mail.*;
import javax.mail.internet.*;
import javax.activation.*;
import java.io.File;

public class CorreoControlador {
    private final String usuario = "apuentesm2@ucentral.edu.co";
    private final String clave = "xdgu drqy bvam pilk";

    public void enviarCorreo(String destinatario, String asunto, String mensaje, String rutaArchivo) {
        if (!destinatario.endsWith("@ucentral.edu.co")) {
            System.out.println("Error: Solo se pueden enviar correos al dominio ucentral.edu.co.");
            return;
        }

        Properties props = new Properties();
        props.put("mail.smtp.host", "smtp.gmail.com");
        props.put("mail.smtp.port", "587");
        props.put("mail.smtp.auth", "true");
        props.put("mail.smtp.starttls.enable", "true");

        Session session = Session.getInstance(props, new Authenticator() {
            protected PasswordAuthentication getPasswordAuthentication() {
                return new PasswordAuthentication(usuario, clave);
            }
        });

        try {
            Message message = new MimeMessage(session);
            message.setFrom(new InternetAddress(usuario));
            message.setRecipients(Message.RecipientType.TO, InternetAddress.parse(destinatario));
            message.setSubject(asunto);
            message.setText(mensaje);

            Transport.send(message);
            System.out.println("Correo enviado con exito a " + destinatario);
        } catch (MessagingException e) {
            System.out.println("Error al enviar el correo: " + e.getMessage());
        }
    }
}
```

📌 **Función en el MVC:**
- Valida el destinatario.
- Configura la conexión SMTP.
- Envía el correo con autenticación.



