<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GroupChat — Decisiones de Diseño del Monolito</h1>
<blockquote>
<p><strong>Por qué lo hicimos así y cómo se escala para la Entrega 2</strong><br>
ST0263 Telemática / SI3007 Sistemas Distribuidos · EAFIT 2026-1<br>
Isabela Acosta Pareja · Sofia Acosta Pareja · Maria Mercedes Olaya López</p>
</blockquote>
<hr>
<h2>Tabla de Contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#1-qu%C3%A9-es-este-documento">Qué es este documento</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#2-por-qu%C3%A9-java-y-spring-boot">Por qué Java y Spring Boot</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#3-el-monolito-est%C3%A1-partido-por-m%C3%B3dulos-a-prop%C3%B3sito">El monolito está partido por módulos a propósito</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#4-autenticaci%C3%B3n-stateless-con-jwt">Autenticación stateless con JWT</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#5-websocket-con-stomp-para-mensajer%C3%ADa-en-tiempo-real">WebSocket con STOMP para mensajería en tiempo real</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#6-base-de-datos-y-archivos">Base de datos y archivos</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#7-presencia-online-en-memoria">Presencia online en memoria</a></li>
<li><a href="https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#8-lo-que-viene-en-la-entrega-2">Lo que viene en la Entrega 2</a></li>
</ol>
<hr>
<h2>1. Qué es este documento</h2>
<p>Este documento explica las decisiones de diseño que tomamos al construir GroupChat como un monolito <strong>(Entrega 1 — Semana 7)</strong> y cómo esas decisiones fueron pensadas con la vista puesta en la arquitectura distribuida que requiere la Entrega 2.</p>
<p>La referencia fue <strong>Microsoft Teams</strong>: grupos con canales de texto, mensajes directos, archivos compartidos y estado online. No es una copia de WhatsApp en cuanto a lo individual — el énfasis está en los grupos.</p>
<blockquote>
<p><strong>Entrega 1 — Monolito funcional (Semana 7)</strong><br>
Un solo servidor Spring Boot en AWS que cumple toda la funcionalidad requerida: autenticación, grupos, canales, mensajería en tiempo real, DMs, archivos y presencia. Está pensado para poder partirse en servicios más adelante, no para quedarse así.</p>
</blockquote>
<hr>
<h2>2. Por qué Java y Spring Boot</h2>
<p>Usamos Java porque ya lo conocíamos de otros cursos. La decisión fue práctica: evitar aprender un lenguaje nuevo mientras se intenta entregar una aplicación compleja en pocas semanas.</p>
<p>Spring Boot específicamente nos dio tres cosas útiles sin configuración extra:</p>
<ul>
<li><strong>Spring Security con JWT stateless</strong> — autenticación lista sin escribir todo desde cero.</li>
<li><strong>Spring WebSocket con STOMP</strong> — mensajería en tiempo real con soporte de topics y SockJS.</li>
<li><strong>Spring Data JPA</strong> — el modelo de datos en clases Java, sin escribir SQL a mano.</li>
</ul>
<p>No elegimos Java por ser la mejor opción técnica para mensajería en tiempo real. Go o Node.js serían más livianos. Lo elegimos porque el tiempo era limitado y ya sabíamos usarlo.</p>
<hr>
<h2>3. El monolito está partido por módulos a propósito</h2>
<p>Aunque todo corre en un solo proceso Java, el código está organizado por funcionalidad y no por capa técnica. Cada módulo tiene su propio controller, servicio, repositorio y modelos:</p>

Módulo | Responsabilidad
-- | --
user/ | Registro, login, gestión de perfil
group/ | Grupos, canales, miembros, invitaciones
messaging/ | Mensajes de grupo y canal, receipts de lectura
dm/ | Conversaciones directas 1-a-1
presence/ | Estado online/offline
file/ | Subida y descarga de archivos
infrastructure/ | JWT, WebSocket, CORS — configuración transversal
shared/ | Enums y manejo de errores global

</body></html><!--EndFragment-->
</body>
</html># GroupChat — Decisiones de Diseño del Monolito

> **Por qué lo hicimos así y cómo se escala para la Entrega 2**  
> ST0263 Telemática / SI3007 Sistemas Distribuidos · EAFIT 2026-1  
> Isabela Acosta Pareja · Sofia Acosta Pareja · Maria Mercedes Olaya López

---

## Tabla de Contenidos

1. [[Qué es este documento](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#1-qu%C3%A9-es-este-documento)](#1-qué-es-este-documento)
2. [[Por qué Java y Spring Boot](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#2-por-qu%C3%A9-java-y-spring-boot)](#2-por-qué-java-y-spring-boot)
3. [[El monolito está partido por módulos a propósito](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#3-el-monolito-est%C3%A1-partido-por-m%C3%B3dulos-a-prop%C3%B3sito)](#3-el-monolito-está-partido-por-módulos-a-propósito)
4. [[Autenticación stateless con JWT](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#4-autenticaci%C3%B3n-stateless-con-jwt)](#4-autenticación-stateless-con-jwt)
5. [[WebSocket con STOMP para mensajería en tiempo real](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#5-websocket-con-stomp-para-mensajer%C3%ADa-en-tiempo-real)](#5-websocket-con-stomp-para-mensajería-en-tiempo-real)
6. [[Base de datos y archivos](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#6-base-de-datos-y-archivos)](#6-base-de-datos-y-archivos)
7. [[Presencia online en memoria](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#7-presencia-online-en-memoria)](#7-presencia-online-en-memoria)
8. [[Lo que viene en la Entrega 2](https://claude.ai/chat/c4158796-ec0b-4243-a26e-34752eca6618#8-lo-que-viene-en-la-entrega-2)](#8-lo-que-viene-en-la-entrega-2)

---

## 1. Qué es este documento

Este documento explica las decisiones de diseño que tomamos al construir GroupChat como un monolito **(Entrega 1 — Semana 7)** y cómo esas decisiones fueron pensadas con la vista puesta en la arquitectura distribuida que requiere la Entrega 2.

La referencia fue **Microsoft Teams**: grupos con canales de texto, mensajes directos, archivos compartidos y estado online. No es una copia de WhatsApp en cuanto a lo individual — el énfasis está en los grupos.

> **Entrega 1 — Monolito funcional (Semana 7)**  
> Un solo servidor Spring Boot en AWS que cumple toda la funcionalidad requerida: autenticación, grupos, canales, mensajería en tiempo real, DMs, archivos y presencia. Está pensado para poder partirse en servicios más adelante, no para quedarse así.

---

## 2. Por qué Java y Spring Boot

Usamos Java porque ya lo conocíamos de otros cursos. La decisión fue práctica: evitar aprender un lenguaje nuevo mientras se intenta entregar una aplicación compleja en pocas semanas.

Spring Boot específicamente nos dio tres cosas útiles sin configuración extra:

- **Spring Security con JWT stateless** — autenticación lista sin escribir todo desde cero.
- **Spring WebSocket con STOMP** — mensajería en tiempo real con soporte de topics y SockJS.
- **Spring Data JPA** — el modelo de datos en clases Java, sin escribir SQL a mano.

No elegimos Java por ser la mejor opción técnica para mensajería en tiempo real. Go o Node.js serían más livianos. Lo elegimos porque el tiempo era limitado y ya sabíamos usarlo.

---

## 3. El monolito está partido por módulos a propósito

Aunque todo corre en un solo proceso Java, el código está organizado por funcionalidad y no por capa técnica. Cada módulo tiene su propio controller, servicio, repositorio y modelos:

| Módulo | Responsabilidad |
|---|---|
| `user/` | Registro, login, gestión de perfil |
| `group/` | Grupos, canales, miembros, invitaciones |
| `messaging/` | Mensajes de grupo y canal, receipts de lectura |
| `dm/` | Conversaciones directas 1-a-1 |
| `presence/` | Estado online/offline |
| `file/` | Subida y descarga de archivos |
| `infrastructure/` | JWT, WebSocket, CORS — configuración transversal |
| `shared/` | Enums y manejo de errores global |

Esto no es un capricho estético. Cuando llegue la Entrega 2, cada uno de estos módulos es un candidato directo a convertirse en un microservicio independiente. El código ya está agrupado; lo que falta es separar los procesos y agregar la comunicación entre ellos.

> **Decisión clave**  
> Primero construir algo que funcione completo y bien estructurado. Luego distribuir. Intentar diseñar microservicios desde el día uno, cuando aún no teníamos claro el dominio del problema, habría resultado en servicios mal delimitados y mucho tiempo perdido en infraestructura antes de tener algo funcionando.

---

## 4. Autenticación stateless con JWT

Decidimos desde el principio no usar sesiones de servidor. Cada petición lleva un JWT en el header `Authorization: Bearer <token>`. El servidor solo verifica la firma — no consulta base de datos para saber quién es el usuario.

El mismo token funciona para las peticiones REST y para la conexión WebSocket (se manda en el header del frame STOMP `CONNECT`). Esto simplifica mucho la lógica de autenticación.

| | Monolito — hoy | Distribuido — Entrega 2 |
|---|---|---|
| **Verificación** | Un servidor verifica los tokens con una clave secreta en `application.properties` | Múltiples servidores leen la clave desde una variable de entorno o un secret manager (AWS Secrets Manager). Todos verifican el mismo token sin compartir estado |
| **Refresh** | Token dura 24h, sin refresh | Agregar refresh tokens: un token de larga duración para renovar el JWT sin pedir contraseña de nuevo |
| **Revocación** | No hay forma de invalidar un token antes de que expire | Lista negra en Redis para revocar tokens en casos como cambio de contraseña o cierre de sesión forzoso |

---

## 5. WebSocket con STOMP para mensajería en tiempo real

Para entregar mensajes en tiempo real sin que el cliente tenga que preguntar cada X segundos (polling), usamos **WebSocket** con el protocolo **STOMP** encima.

STOMP nos da un sistema de topics: el cliente se suscribe a los canales que le interesan (por ejemplo `/topic/channel.42`) y el servidor publica mensajes ahí. Todos los suscritos los reciben automáticamente. Esto se parece mucho a cómo funciona un Message Broker, solo que sin el broker externo.

###  El broker está en memoria — el límite más importante del monolito

Spring incluye un broker de mensajes en memoria. Funciona perfecto con un solo servidor. El problema: si corremos dos instancias en paralelo, un mensaje publicado en la instancia A no llega a los clientes conectados en la instancia B. Por eso el monolito no puede escalar horizontalmente en esta capa.

| | Monolito — hoy | Distribuido — Entrega 2 |
|---|---|---|
| **Broker** | Broker en memoria de Spring — sin dependencias externas | RabbitMQ o Redis Pub/Sub como broker compartido. Spring soporta esto con un cambio de configuración. Todas las instancias se conectan al mismo broker |
| **Escalado** | Un solo servidor atiende todas las conexiones WebSocket | Con un broker externo, cualquier instancia puede recibir el mensaje y publicarlo al broker. Todos los clientes lo reciben sin importar a qué instancia estén conectados |
| **gRPC** | No está implementado en el monolito | Para comunicación interna entre microservicios (ej: el servicio de mensajería consulta el de usuarios), gRPC es más eficiente que REST. Se agrega en la Entrega 2 |

---

## 6. Base de datos y archivos

### Una sola base de datos PostgreSQL

En el monolito, todos los módulos comparten una sola instancia de PostgreSQL. El esquema está bien normalizado y las tablas están claramente separadas por dominio, lo que facilita partirlas más adelante.

| | Monolito — hoy | Distribuido — Entrega 2 |
|---|---|---|
| **Base de datos** | Una sola PostgreSQL compartida por todos los módulos | Cada microservicio tiene su propia base de datos (Database per Service). El servicio de usuarios no puede hacer JOIN directo con la tabla de mensajes — la información cruzada se obtiene via API o eventos |
| **Transacciones** | Transacciones ACID entre módulos — por ejemplo, crear grupo y agregar miembro en la misma transacción | Transacciones distribuidas con sagas: si falla un paso, se ejecuta una compensación. Más complejo, pero necesario cuando los datos están en bases separadas |
| **Migraciones** | `ddl-auto=update` — Hibernate crea las tablas automáticamente | Migraciones controladas con Flyway o Liquibase. En producción nunca se cambia el esquema automáticamente |

### Archivos en Base64 en PostgreSQL

Los archivos que suben los usuarios (imágenes, documentos) los guardamos convertidos a Base64 directamente en una columna de la base de datos. Es la solución más simple para el monolito: sin dependencias externas, sin configurar almacenamiento separado.

**Por qué esto no escala:** Base64 aumenta el tamaño del archivo un 33%. Leer un archivo grande implica traer una fila enorme de PostgreSQL a memoria. Para muchos usuarios concurrentes descargando archivos, esto satura la base de datos. En la Entrega 2 esto se migra a un sistema de almacenamiento de objetos.

| | Monolito — hoy | Distribuido — Entrega 2 |
|---|---|---|
| **Almacenamiento** | Archivos en Base64 en columna TEXT de PostgreSQL | Amazon S3 o MinIO (alternativa open-source). El servidor genera una URL pre-firmada, el cliente descarga directamente de S3 sin pasar por el servidor Java |
| **Descarga** | El endpoint `/api/files/{id}` decodifica y responde los bytes | El endpoint solo genera la URL de descarga. La transferencia del archivo no pasa por el servidor de la aplicación |

---

## 7. Presencia online en memoria

El estado online/offline de los usuarios se guarda en un `Set` en memoria del servidor Java. Al conectar por WebSocket, el `userId` entra al Set. Al desconectar, sale y se guarda el `last_seen` en PostgreSQL.

No guardamos cada cambio de estado en la base de datos porque esa información cambia constantemente y no necesita sobrevivir a un reinicio del servidor.

| | Monolito — hoy | Distribuido — Entrega 2 |
|---|---|---|
| **Almacenamiento** | `Set<Long>` en memoria — rápido, simple, sin dependencias | Redis con TTL: al conectar se registra una clave que expira en 60 segundos. Un heartbeat del cliente la renueva. Al desconectar o expirar, el usuario queda offline. Redis es compartido entre todas las instancias |
| **Escalado** | Solo funciona con un servidor — si hay dos instancias, el Set no está sincronizado | Con Redis, cualquier instancia puede consultar el estado de presencia de cualquier usuario |

---

## 8. Lo que viene en la Entrega 2

El proyecto pide para la Entrega 2 (Semana 13) una arquitectura distribuida real con microservicios, comunicación asíncrona y despliegue en AWS. Estas son las transformaciones concretas que hay que hacer sobre el monolito:

| Monolito — Entrega 1 | Distribuido — Entrega 2 |
|---|---|
| Un proceso Java — monolito | Mínimo 3 microservicios: usuarios, grupos/mensajería, archivos |
| Comunicación interna: llamadas a métodos Java | REST entre servicios públicos + gRPC para comunicación interna de baja latencia |
| Sin mensajería asíncrona | Kafka o RabbitMQ para eventos: mensaje enviado, usuario conectado, archivo subido |
| Broker WebSocket en memoria | RabbitMQ o Redis Pub/Sub como broker compartido entre instancias |
| Una sola PostgreSQL | Base de datos por servicio + replicación y particionamiento donde aplique |
| Archivos en Base64 en DB | Amazon S3 o MinIO para almacenamiento de objetos |
| Presencia en memoria del servidor | Redis compartido con TTL |
| Un solo servidor en AWS EC2 | EKS (Kubernetes) con múltiples pods, ingress y autoescalado |
| Sin coordinación distribuida | etcd o Consul para configuración y descubrimiento de servicios |
| Logs en consola | Logs centralizados (CloudWatch o ELK Stack) + métricas básicas |