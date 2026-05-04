# Tipos de Pruebas

En este taller se aplican tres niveles de prueba, cada uno con un propósito diferente:

---

## Comparación general

| Característica | Unitaria | Integración | Sistema |
|---|---|---|---|
| **Qué verifica** | Una clase aislada | Interacción entre capas | El sistema completo |
| **Velocidad** | Muy rápida | Media | Más lenta |
| **Dependencias** | Ninguna (mocks) | BD en memoria (H2) | Servidor HTTP real |
| **Herramienta** | JUnit + Mockito | JUnit + H2 | Spring Boot Test + TestRestTemplate |
| **Ejemplo en el proyecto** | `RegistryWithMockTest` | `RegistryTest` | `RegistryControllerIT` |

---

## Pruebas Unitarias

Verifican **una sola clase** de forma completamente aislada.
Las dependencias externas se reemplazan por **mocks** (Mockito).

```java
// Ejemplo: el repositorio es simulado, no hay BD real
repo = mock(RegistryRepositoryPort.class);
when(repo.existsById(7)).thenReturn(true);
```

**Cuándo usarlas:** para validar reglas de negocio puras (si la persona es menor de edad,
si el ID es inválido, etc.) sin necesidad de infraestructura.

---

## Pruebas de Integración

Verifican que **dos o más módulos reales** funcionen correctamente juntos.
En este proyecto se prueba la relación entre `Registry` (caso de uso) y
`RegistryRepository` (adaptador de BD con H2).

```java
// La BD H2 es real — se hacen INSERTs y SELECTs de verdad
repo = new RegistryRepository("jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1");
repo.initSchema();
registry.registerVoter(person); // ejecuta INSERT real
assertTrue(repo.existsById(100)); // ejecuta SELECT real
```

**Cuándo usarlas:** para confirmar que la lógica de negocio y la persistencia
se comportan correctamente de extremo a extremo (sin HTTP).

---

## Pruebas de Sistema

Verifican el sistema como **caja negra**, a través de su interfaz pública HTTP.
No se conoce ni importa la implementación interna.

```java
// Se envía un JSON real a un servidor HTTP embebido
ResponseEntity<String> resp = rest.postForEntity("/register", request, String.class);
assertEquals(HttpStatus.OK, resp.getStatusCode());
assertEquals("VALID", resp.getBody());
```

**Cuándo usarlas:** para validar que el flujo completo (request → lógica → BD → response)
funciona correctamente, igual que lo haría un cliente real.
