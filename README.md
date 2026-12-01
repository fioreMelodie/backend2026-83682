# backend2026-83682

Backend del sistema de gestión para una **clínica veterinaria**, desarrollado como
proyecto de la asignatura de programación (2026).

## Stack

- **Java 21** + **Spring Boot 4.0.4**
- Spring Data JPA · Spring Web · Spring Validation
- **MySQL** como motor de base de datos
- Autenticación con **JWT** (jjwt)
- Envío de correo vía SMTP (Spring Mail)
- Lombok

## Módulos

Gestión de clientes, mascotas, atención clínica, autenticación con login y
sesión por token, y notificaciones por correo.

## Cómo ejecutarlo

Requisitos: JDK 21 y una instancia de MySQL accesible.

```bash
# configurar la conexión a BD en src/main/resources/application.properties
./mvnw spring-boot:run
```

La API queda disponible en `http://localhost:8080`.

## Ramas

| Rama | Contenido |
|---|---|
| `master` | Base del proyecto hasta el segundo parcial |
| `gmora` | Rama de desarrollo, incluye login/JWT y los últimos ajustes |

## Créditos

Este repositorio es una copia del proyecto de clase original de
[@giovannimora0527](https://github.com/giovannimora0527) ([backend2026-83682](https://github.com/giovannimora0527/backend2026-83682)),
conservada aquí con su historial completo. La autoría de los commits originales
es suya; los commits posteriores a esta nota son aportes propios.

## Licencia

GPL-2.0 — ver [LICENSE](LICENSE).
