# Tareas asíncronas con el componente Messenger de Symfony

Demo **autocontenida** (clone & run con Docker) del [componente Messenger](https://symfony.com/doc/current/messenger.html) de Symfony, aplicado a un caso real: **notificar a los suscriptores cuando se publica un artículo**, sin hacerlos esperar.

> 📝 **Post del blog:** [Messenger en Symfony: sacá el trabajo lento fuera del request](https://sincrodev.com/blog/symfony-messenger-tareas-async-fuera-del-request/)

Es la **segunda parte** de una serie. La primera ([flujo editorial con Workflow](https://github.com/walteru/symfony-workflow-flujo-editorial)) modela los estados de un artículo; acá retomamos justo el momento en que entra a `publicado` y, en vez de mandar los mails dentro del request, los **encolamos** para que un worker los procese en segundo plano.

```
Click "Publicar"  ──▶  entered.publicado  ──▶  $bus->dispatch(NotificarSuscriptores)
       │                                                    │
   responde YA (ms)                                  (encola en Redis)
                                                            │
                                                            ▼
                                              worker: messenger:consume
                                              manda los mails (lento) sin
                                              bloquear al usuario
```

## Qué muestra

- **Despachar ≠ procesar.** El controller hace `dispatch()` y responde al instante; el handler corre después, en el worker.
- **El interruptor sync→async es una línea** de `config/packages/messenger.yaml` (el `routing` a `async`).
- **Continuidad con el Workflow:** el `dispatch` sale del evento `entered.publicado`, el mismo lugar donde el post anterior sellaba la fecha.
- **Reintentos y cola de fallidos** configurados (backoff exponencial + `failure_transport`).

> La gracia se ve sola: publicá el artículo que viene en estado *aprobado* y mirá que la respuesta es inmediata, pero las **notificaciones aparecen unos segundos después** (refrescando la ficha) — las va escribiendo el worker. Cada "envío" tiene una pausa a propósito para simular la latencia de un mail real.

## Requisitos

Solo **Docker** y **Docker Compose**. No necesitás PHP ni Composer en tu máquina: el primer arranque instala las dependencias dentro del contenedor.

## Cómo correrlo

```bash
make start      # construye y levanta web + worker + redis (http://localhost:8093)
make migrate    # crea la base SQLite y el esquema
make fixtures   # carga artículos de ejemplo y 5 suscriptores
```

Abrí <http://localhost:8093>, entrá al artículo **«Sacá el trabajo lento del request»** (ya está *aprobado*) y publicalo. En otra pestaña:

```bash
make worker-logs   # mirá al worker tomar el mensaje y procesarlo en vivo
```

Otros comandos (`make help` los lista todos):

```bash
make failed         # mensajes que agotaron sus reintentos (cola de fallidos)
make failed-retry   # reintentarlos a mano
make test           # tests (dispatch al publicar + handler)
make console c="debug:messenger"   # lista mensajes y handlers detectados
make down           # baja todo
```

## Cómo está armado

| Pieza | Archivo |
|---|---|
| Configuración de transports, routing y reintentos | `src/config/packages/messenger.yaml` |
| Mensaje (DTO, solo datos) | `src/src/Message/NotificarSuscriptores.php` |
| Handler (el trabajo lento, corre en el worker) | `src/src/MessageHandler/NotificarSuscriptoresHandler.php` |
| Dónde se despacha (evento del Workflow) | `src/src/Workflow/PublicacionSubscriber.php` (`alPublicar`) |
| Suscriptores y registro de envíos | `src/src/Entity/Suscriptor.php`, `Notificacion.php` |
| El worker | servicio `worker` en `docker-compose.yml` |
| Tests | `src/tests/` |

## Cómo funciona el async acá

- **Cola:** Redis (servicio `redis`, sin exponer al host). El DSN está en `MESSENGER_TRANSPORT_DSN`. Cambiándolo a `doctrine://default` correría sobre la misma base SQLite, sin Redis.
- **Worker:** un segundo contenedor con la **misma imagen y el mismo código** que la web; lo único que cambia es el comando (`messenger:consume async`). Así se ve el reparto de roles: la web *encola*, el worker *procesa*.
- **Mails:** `MAILER_DSN=null://` — no se manda nada de verdad, pero el camino del `MailerInterface` es real. Lo "lento" lo simula una pausa en el handler.
- **Fallos:** si un handler revienta, el mensaje se reintenta (1s, 2s, 4s) y, agotados los intentos, va al `failure_transport` (Doctrine) para inspeccionarlo con `make failed`.

## Stack

- Symfony 6.4 (PHP 8.3) · Messenger + Redis transport · Doctrine ORM con **SQLite**
- Mailer (transport `null`) · Twig · Apache en el contenedor web

## La serie Fast Track

Este es el **#2** de una serie que desentraña secciones de *[Symfony: The Fast Track](https://symfony.com/doc/6.4/the-fast-track/en/index.html)* con casos de uso reales. Los tres componen sobre el mismo evento `entered.publicado` del Workflow:

- **#1 Workflow** — estados, guards y eventos · [repo](https://github.com/walteru/symfony-workflow-flujo-editorial) · [post](https://sincrodev.com/blog/symfony-workflow-maquina-estados-flujo-editorial/)
- **#2 Messenger** — trabajo lento fuera del request · [repo](https://github.com/walteru/symfony-messenger-tareas-async) · [post](https://sincrodev.com/blog/symfony-messenger-tareas-async-fuera-del-request/)
- **#3 HttpCache + ESI** — páginas públicas rápidas · [repo](https://github.com/walteru/symfony-cache-paginas-publicas) · [post](https://sincrodev.com/blog/symfony-cache-paginas-publicas-rapidas-sin-servir-viejo/)

## Licencia

MIT — ver [LICENSE](LICENSE).
