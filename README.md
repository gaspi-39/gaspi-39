<div align="center">

# Gaspar Lazarte

![Typing](https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=3500&pause=1200&color=7EE787&width=560&lines=Backend+developer+%7C+Java+21+%2B+Spring+Boot;AI+Engineering+%7C+Evals+de+prompts;Arquitectura+as%C3%ADncrona+%7C+RabbitMQ;Open+source+%7C+JVM-MCP)

Desarrollador backend · Estudiante de Analista Programador · En búsqueda de mi primera experiencia profesional

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=gaspi-39&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=false)](https://github.com/gaspi-39)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=gaspi-39&layout=compact&theme=tokyonight)](https://github.com/gaspi-39)

</div>

---

## Sobre mí

Me especializo en desarrollo backend con **Java y Spring Boot**, trabajando en arquitectura asíncrona, persistencia, diseño de APIs y AI Engineering aplicado a sistemas reales. Consolido bases sólidas mientras aplico buenas prácticas: pruebas, reflexión y entender el por qué detrás de cada herramienta.

Prefiero construir desde cero para comprender cómo funcionan las cosas: de ahí salió mi mini ORM. Hoy canalizo eso en sistemas con colas, reintentos y estados persistentes, en un pipeline de evaluación de prompts con salidas validadas, y aporto a proyectos open source del ecosistema Java.

---

## Stack

> Hacé click en cada categoría para ver las tecnologías (pasá el mouse por cada icono).

<details>
<summary><b> Backend</b></summary>
<br>

<img src="https://img.shields.io/badge/Java%2021-007396?style=flat-square&logo=openjdk&logoColor=white" title="Java 21 — lenguaje principal" alt="Java 21">
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" title="Spring Boot 3.5" alt="Spring Boot">
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" title="Node.js" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" title="Express" alt="Express">
<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" title="NestJS" alt="NestJS">

</details>

<details>
<summary><b> Datos y mensajería</b></summary>
<br>

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" title="PostgreSQL" alt="PostgreSQL">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" title="MySQL" alt="MySQL">
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white" title="RabbitMQ — colas, DLX y delayed exchange" alt="RabbitMQ">

</details>

<details>
<summary><b> Herramientas y prácticas</b></summary>
<br>

<img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" title="Maven" alt="Maven">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" title="Docker y Docker Compose" alt="Docker">
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" title="Linux / GNU" alt="Linux">
<img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white" title="Bash" alt="Bash">
<img src="https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white" title="JUnit — tests unitarios" alt="JUnit">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" title="Git y pull requests" alt="Git">

</details>

---

## Proyectos recientes

### desk-help-ai — [desk-help-ai](https://github.com/gaspi-39/desk-help-ai)

Aplicación de **AI Engineering** en Java que convierte mensajes de leads en tickets estructurados (`LeadTicket`) con salida validada por JSON Schema, y un pipeline de evaluación reproducible para iterar sobre prompts sin adivinar.

- **Extracción validada**: llama a un endpoint compatible con OpenAI, valida la respuesta contra un schema y reglas de negocio, y captura latencia y tokens.
- **Pipeline de evals**: modos `eval`, `score`, `report` y `compare` sobre `evals/cases.jsonl`, con pass rate, desglose por categoría y campo, latencia p50/p95 y detección de regresiones entre corridas.
- **Scoring con embeddings locales**: compara `serviceInterested` por similitud coseno con `embeddinggemma` en Ollama en vez de exigir coincidencia exacta.
- **Iteración guiada por evidencia**: diagnosticar los fallos caso por caso (scorer, dataset y prompt) permitió subir el pass rate de `0.37` a `0.9` sin cambiar el modelo.

[Ver código](https://github.com/gaspi-39/desk-help-ai)

### Async Task Processor — [queue-task-processor](https://github.com/gaspi-39/queue-task-processor)

API que recibe tareas pesadas, las encola y las procesa con workers en background. El cliente recibe `202 Accepted` con un id y consulta el estado después.

- **Java 21 + Spring Boot 3.5**, PostgreSQL y RabbitMQ levantados con Docker Compose.
- El mensaje de la cola lleva solo el `id`: el payload vive en Postgres, así el estado es consultable aunque el worker esté caído.
- **Reintentos con backoff exponencial** (`2^intentos * 10s`) mediante TTL + Dead Letter Exchange. Agotados los reintentos, la tarea queda en `FAILED` con su error y se publica en `task.dlq`.
- **Prioridades** (`x-max-priority=10`) y **tareas programadas** con exchange `x-delayed-message` + header `x-delay`.
- Tareas periódicas con `@Scheduled`, configurables por `task.periodic.cron`.

[Ver código](https://github.com/gaspi-39/queue-task-processor) · [Arquitectura y ejemplos](https://github.com/gaspi-39/queue-task-processor#readme)

### csv-batch-importer — [csv-batch-importer](https://github.com/gaspi-39/csv-batch-importer)

Job batch que lee un CSV finito, filtra filas inválidas y escribe en PostgreSQL por chunks, con foco en idempotencia y tolerancia a fallos.

- **Java 21 + Spring Boot 4.2 / Spring Batch 6.1**, Spring Data JPA y PostgreSQL levantado con Docker Compose.
- `FlatFileItemReader` → `ItemProcessor` (descarta filas sin `externalId`) → `ItemWriter` con `chunk(100)` y `JobRepository` JDBC (tablas `BATCH_*`).
- **Idempotencia basada en la DB**: `UNIQUE (external_id)` + upsert `ON CONFLICT DO NOTHING`, sin estado externo; el checkpoint del job lo guarda Spring Batch.
- Verificado end-to-end en vivo: con 6 filas (1 inválida), el job termina `COMPLETED`, carga 5 filas y registra `filter_count=1`.

[Ver código](https://github.com/gaspi-39/csv-batch-importer)

### mini-orm — [mini-orm](https://github.com/gaspi-39/mini-orm)

ORM escrito desde cero para entender cómo funciona Hibernate y afianzar programación orientada a objetos.

- Anotaciones propias (`@Table`, `@Id`, `@Column`) y mapeo reflexivo de filas a entidades (`EntityMapper`).
- `Repository<T>` genérico y `ReflectiveRepository` con operaciones CRUD.
- `ConnectionFactory` y suite de tests unitarios con JUnit.

[Ver código](https://github.com/gaspi-39/mini-orm)

### Contribuciones open source — [JVM-MCP](https://github.com/oscarbol09/jvm-mcp)

Servidor MCP en Java 21 que expone memoria, threads, beans de Spring y pools HikariCP en vivo mediante Attach API, sin modificar la aplicación destino.

- [PR #295](https://github.com/oscarbol09/jvm-mcp/pull/295) mergeado: fix de timeout e interrupción del worker en la herramienta `tools`.
- [PR #237](https://github.com/oscarbol09/jvm-mcp/pull/237) mergeado: explicar correctamente un pool HikariCP vacío cuando faltan MBeans.
- Participación en issues y revisión de cambios del upstream.

[Fork Personal](https://github.com/gaspi-39/jvm-mcp) · [Upstream](https://github.com/oscarbol09/jvm-mcp)

---

## Forma de trabajar

- **Construyo desde cero para entender el por qué**, no solo para que compile: el mini ORM y el procesador asíncrono nacieron de esa idea.
- **Verificación end-to-end antes de dar algo por terminado**: levanto el sistema con Docker y valido en vivo con `curl`, `psql` y la UI del broker, no solo con el build verde.
- **TDD y tests antes que el código** cuando el contrato está en juego; prefiero un test de round-trip antes que tests de mitad.
- **Sprints cortas con una fuente de verdad**: una nota por proyecto, un ítem por vez, tildado recién cuando está verificado.
- **Conventional Commits** en inglés, un commit por bloque, y ramas `feature/`, `fix/`, `hotfix/` vía pull requests.
- **Análisis funcional antes de programar**: definí arquitectura, modelo de datos (ERD), contrato REST (OpenAPI 3) y plan de sprints para un sistema de seguimiento de hábitos.

---

<div align="center">

### Contacto

<a href="mailto:lazartegaspar@gmail.com"><img src="https://img.shields.io/badge/Email-lazartegaspar%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
<a href="https://www.linkedin.com/in/gasparlazarte/"><img src="https://img.shields.io/badge/LinkedIn-gasparlazarte-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/gaspi-39"><img src="https://img.shields.io/badge/GitHub-gaspi--39-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>

[![Streak](https://streak-stats.demolab.com/?user=gaspi-39&theme=tokyonight&hide_border=true)](https://github.com/gaspi-39)

</div>
