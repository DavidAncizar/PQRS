# Sistema de PQRS

Aplicación web para gestionar peticiones, quejas, reclamos y sugerencias. Las personas usuarias pueden registrarse, iniciar sesión, enviar solicitudes y consultar las que han enviado. La interfaz de administración permite atender y responder solicitudes. El proyecto incluye un componente para el envío de correo.

## Tecnologías

Java 8, Java EE 8, JSP y servlets para la aplicación web, MySQL para los datos, JavaMail para el correo y Maven para el empaquetado.

| Ruta | Contenido |
| --- | --- |
| [`PQRS/src/main/java/servlets/`](PQRS/src/main/java/servlets) | Registro, acceso y operaciones sobre solicitudes. |
| [`PQRS/src/main/webapp/`](PQRS/src/main/webapp) | Vistas JSP para usuarios y administración. |
| [`basededatos.sql`](basededatos.sql) | Script SQL incluido en el repositorio. |

## Ejecutar en local

1. Prepara una instancia de MySQL e importa el script SQL en una base de datos de pruebas.
2. Ajusta la conexión a MySQL y, si vas a probar las notificaciones, la configuración de correo en tu entorno local.
3. Con un JDK compatible con Java 8 y Maven, ejecuta:

   ```sh
   cd PQRS
   mvn clean package
   ```

4. Despliega `target/PQRS-1.0-SNAPSHOT.war` en un servidor compatible con la API `javax.servlet` y abre el contexto asignado.
