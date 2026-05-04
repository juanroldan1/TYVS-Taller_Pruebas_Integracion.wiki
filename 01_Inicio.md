# Taller de Pruebas de Integración y Sistema — Registraduría

## Descripción del dominio

Este proyecto simula el sistema de registro de votantes de una **Registraduría**.
El sistema valida y registra ciudadanos aplicando reglas de negocio como:

- El ciudadano debe estar vivo.
- Debe ser mayor de edad (≥ 18 años).
- Debe tener un ID positivo y único.

Si todas las reglas se cumplen, el votante queda persistido en la base de datos.

---

## Propósito del sistema

Aplicar y demostrar el diseño e implementación de **pruebas de integración y de sistema**
sobre una aplicación con **arquitectura limpia**, utilizando:

- **JUnit 4** — pruebas unitarias y de integración.
- **H2** — base de datos en memoria para pruebas de integración reales.
- **Mockito** — dobles de prueba para aislar el caso de uso.
- **Spring Boot Test + TestRestTemplate** — pruebas de sistema sobre endpoints HTTP.
- **JaCoCo** — reporte de cobertura de código.

---

## Miembros del equipo

| Nombre completo               | Correo institucional        |
| ----------------------------- | --------------------------- |
| Juan David Sanchez Roldán     | juansanrol@unisabana.edu.co |
| Yuly Dayana Rodriguez Salcedo | yulyrosa@unisabana.edu.co   |
| Brayan presiga sepulveda      | brayanprse@unisabana.edu.co |

---

## Ejecución del proyecto

```bash
# Compilar y ejecutar todas las pruebas (unitarias + integración + sistema + cobertura)
mvn clean verify
```

```bash
# Solo pruebas unitarias
mvn test
```

El reporte de cobertura queda disponible en:

```
target/site/jacoco/index.html
```
