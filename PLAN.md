# Plan de ruta — PapelCodices

Servicio de impresión en línea con validación de documentos y agente nocturno.

**Stack:** Java 21 + Spring Boot 4.0.0 + Maven + H2 (dev) → PostgreSQL (prod) + Flyway + Spring Security + Spring Batch

**Estado actual:** Fase 1 casi terminada (Spring Boot corriendo en 8081).

---

## FASE 1 — Esqueleto

**Objetivo:** Spring Boot corriendo, responde a una ruta pública.

- [ ] `curl -i http://localhost:8081/api/health` → confirmar 200 `{"status":"ok"}`
- [ ] Documentar en `README.md` cómo arrancar (`mvn spring-boot:run`)
- [ ] `git add . && git commit -m "Fase 1: esqueleto Spring Boot"`

**Entregable:** servidor que responde a `/api/health` con 200.

**Criterio de terminado:** `curl` devuelve `200` con `{"status":"ok"}` desde otra terminal.

**Archivos creados:**
- `config/SecurityConfig.java`
- `controller/HealthController.java`
- `application.properties` (con `server.port=8081`)

**Tiempo estimado:** 0 (casi terminada).

---

## FASE 2 — Modelo de datos

**Objetivo:** entidades JPA que se convierten en tablas, repositorios que consultan, H2 en memoria.

**Tareas:**

1. **Configurar H2 en `application.properties`**
   ```properties
   server.port=8081
   spring.application.name=PapelCodices

   # H2 en memoria (para desarrollo)
   spring.datasource.url=jdbc:h2:mem:papelcodices
   spring.datasource.driverClassName=org.h2.Driver
   spring.datasource.username=sa
   spring.datasource.password=

   # Hibernate: crear/actualizar tablas automáticamente (solo dev)
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true

   # Consola H2 (http://localhost:8081/h2-console)
   spring.h2.console.enabled=true