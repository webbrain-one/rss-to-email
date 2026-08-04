

# rss-to-email

Servicio de suscripción RSS construido con Datomic Ions. Alojado en https://rssto.email.

# Usar como plantilla

Este repositorio puede usarse como una versión completa (con todo incluido) del proyecto inicial de ion, ya que algunas de las siguientes cosas ya están configuradas:

- lambda proxies
- encabezados CORS
- logging
- pruebas
- redirección de base de datos para pruebas

# Instalación

## Requisitos
1. Clojure
2. Un despliegue en Datomic Cloud. (Puedes configurar uno fácilmente usando una plantilla de cloudformation, siguiendo [estas instrucciones](https://docs.datomic.com/cloud/getting-started/getting-started.html))
3. [Babashka](https://github.com/babashka/babashka) (si deseas ejecutar el script de despliegue)
4. SES configurado para tu cuenta de Amazon

## Configuración
- Edita `config.edn` con el :region, :system y :endpoint correctos de tu despliegue en Datomic Cloud.
- Edita las constantes en `datomic.ion.rsstoemail.mailer` para la dirección de correo de remitente correcta y las URLs de redirección.
- Para que el poller se ejecute realmente, busca la Lambda `*-poll-all` en tu consola de AWS y agrega una [regla de EventBridge para que se ejecute en un horario](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-schedule.html)

## Despliegue

Elige una de las siguientes opciones:
- Si tienes Babashka, ejecuta `./deploy.clj`.
- [Publicar y desplegar](https://docs.datomic.com/cloud/ions/ions-tutorial.html#invoke-push) usando los comandos de `ion-dev` directamente.

## Pruebas

- `clojure -Mtest` para ejecutar pruebas unitarias y de integración
- Para verificar que todo está configurado correctamente, puedes ejecutar algunos comandos desde el REPL:
```clojure
;; cargar namespaces y asegurarse de que el esquema de la BD ha sido creado
(load-file "siderail/setup.repl")
;; solicitar una suscripción
(rsstoemail/request-sub (rsstoemail/get-connection) "<email>" "<feed>")
;; ejecutar el poller
(lambdas/poll-all {})
```
