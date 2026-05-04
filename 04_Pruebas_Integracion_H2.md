# Pruebas de Integración con H2

Las pruebas de integración validan la interacción **real** entre el caso de uso
`Registry` y el repositorio `RegistryRepository`, usando una base de datos H2 en memoria.

---

## ¿Cómo se conectan las capas?

```
RegistryTest (prueba)
    │
    ├── crea → RegistryRepository("jdbc:h2:mem:regdb")  [infrastructure]
    │              │
    │              └── ejecuta DDL: CREATE TABLE registry(...)
    │
    └── crea → Registry(repo)                           [application]
                   │
                   └── llama → registerVoter(person)
                                   │
                                   ├── repo.existsById() → SELECT en H2
                                   └── repo.save()       → INSERT en H2
```

---

## Configuración de H2

```java
@Before
public void setup() throws Exception {
    String jdbc = "jdbc:h2:mem:regdb;DB_CLOSE_DELAY=-1";
    repo = new RegistryRepository(jdbc);
    repo.initSchema();  // CREATE TABLE IF NOT EXISTS registry(...)
    repo.deleteAll();   // DELETE FROM registry — aísla cada test
    registry = new Registry(repo);
}
```

`DB_CLOSE_DELAY=-1` mantiene la BD activa durante toda la sesión de pruebas.
`deleteAll()` garantiza que cada test empieza con la tabla vacía.

---

## Casos de prueba implementados

### Clase: [`RegistryTest.java`](../src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryTest.java)

| # | Método | Caso | Resultado esperado | Verifica BD |
|---|--------|------|--------------------|-------------|
| 1 | `shouldRegisterValidPerson` | Persona adulta, viva, ID válido | `VALID` | `existsById(100) = true` |
| 2 | `shouldPersistValidVoterAndRejectDuplicates` | Dos personas mismo ID | `VALID` → `DUPLICATED` | Solo 1 registro |
| 3 | `shouldRejectUnderagePerson` | Edad = 17 | `UNDERAGE` | `existsById(301) = false` |
| 4 | `shouldAcceptPersonWithExactly18Years` | Edad = 18 (borde) | `VALID` | `existsById(302) = true` |
| 5 | `shouldRejectDeadPerson` | `alive = false` | `DEAD` | `existsById(401) = false` |
| 6 | `shouldRejectPersonWithZeroId` | ID = 0 | `INVALID` | `existsById(0) = false` |
| 7 | `shouldRejectPersonWithNegativeId` | ID = -5 | `INVALID` | — |
| 8 | `shouldRejectNullPerson` | `null` | `INVALID` | — |
| 9 | `shouldRegisterMultipleValidPersons` | Dos personas IDs distintos | `VALID`, `VALID` | Ambos en BD |
| 10 | `shouldThrowWhenDatabaseIsUnreachable` | URL de BD inválida | `IllegalStateException` | — |

---

## Ejemplo de prueba (formato AAA)

```java
@Test
public void shouldRejectDeadPerson() throws Exception {
    // Arrange
    Person p = new Person("Luis", 401, 40, Gender.MALE, false);

    // Act
    RegisterResult result = registry.registerVoter(p);

    // Assert – resultado de negocio
    assertEquals(RegisterResult.DEAD, result);
    // Assert – verificación real en H2
    assertFalse("No debe existir registro de persona fallecida", repo.existsById(401));
}
```

---

## Ventajas de usar H2

- No requiere instalación de base de datos externa.
- Se crea y destruye en memoria por cada ejecución.
- Permite verificar persistencia real (INSERT, SELECT) sin afectar datos de producción.
