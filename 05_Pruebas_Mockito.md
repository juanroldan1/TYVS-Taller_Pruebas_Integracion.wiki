# Pruebas con Mockito

Las pruebas con Mockito simulan el repositorio para validar **exclusivamente
la lógica del caso de uso** `Registry`, sin depender de ninguna base de datos.

---

## ¿Qué es un mock?

Un mock es un **objeto simulado** que reemplaza una dependencia real.
Permite definir exactamente qué debe devolver cuando se le llama,
y luego verificar si fue llamado de la forma esperada.

---

## Configuración base

```java
@Before
public void setUp() {
    repo = mock(RegistryRepositoryPort.class); // crea el doble de prueba
    registry = new Registry(repo);             // inyecta el mock
}
```

---

## Casos de prueba implementados

### Clase: [`RegistryWithMockTest.java`](../src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java)

| # | Método | Caso | `when(...)` | `verify(...)` | Resultado |
|---|--------|------|-------------|---------------|-----------|
| 1 | `shouldReturnDuplicatedWhenRepoSaysExists` | ID duplicado | `existsById(7)=true` | `never().save(...)` | `DUPLICATED` |
| 2 | `shouldCallSaveWhenPersonIsValid` | Persona válida | `existsById(10)=false` | `times(1).save(10,...)` | `VALID` |
| 3 | `shouldReturnDeadWithoutAccessingRepo` | `alive=false` | — | `never().existsById(...)` | `DEAD` |
| 4 | `shouldReturnUnderageWithoutAccessingRepo` | Edad < 18 | — | `verifyNoInteractions(repo)` | `UNDERAGE` |
| 5 | `shouldPropagateExceptionWhenSaveFails` | Error en `save()` | `thenThrow(SQLException)` | — | `IllegalStateException` |
| 6 | `shouldPropagateExceptionWhenExistsByIdFails` | Error en `existsById()` | `thenThrow(SQLException)` | — | `IllegalStateException` |
| 7 | `shouldReturnInvalidForZeroIdWithoutHittingRepo` | ID = 0 | — | `verifyNoInteractions(repo)` | `INVALID` |

---

## Ejemplos clave

### `when(...)` — simular comportamiento

```java
// El mock dice "ese ID ya existe"
when(repo.existsById(7)).thenReturn(true);
```

### `verify(repo, never()).save(...)` — asegurar que NO se llamó

```java
// Si hay duplicado, save() nunca debe ejecutarse
verify(repo, never()).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

### `verify(repo, times(1)).save(...)` — asegurar que SÍ se llamó exactamente una vez

```java
// Para una persona válida, save() debe invocarse con los parámetros correctos
verify(repo, times(1)).save(10, "Pedro", 35, true);
```

### `thenThrow(...)` — simular excepción de BD

```java
// Simula un fallo en la capa de persistencia
doThrow(new SQLException("Simulated DB error"))
    .when(repo).save(anyInt(), anyString(), anyInt(), anyBoolean());
```

### `verifyNoInteractions(repo)` — asegurar que el repo no fue tocado

```java
// Para DEAD y UNDERAGE, la validación ocurre antes de consultar la BD
verifyNoInteractions(repo);
```

---

## FakeRepository (reto adicional)

### Clase: [`FakeRepository.java`](../src/test/java/edu/unisabana/tyvs/registry/application/usecase/FakeRepository.java)

Implementación alternativa a Mockito que guarda datos en un `HashMap` en memoria.

```java
public class FakeRepository implements RegistryRepositoryPort {
    private final Map<Integer, RegistryRecord> store = new HashMap<>();

    @Override
    public boolean existsById(int id) { return store.containsKey(id); }

    @Override
    public void save(int id, String name, int age, boolean isAlive) {
        store.put(id, new RegistryRecord(id, name, age, isAlive));
    }
    // ...
}
```

**Diferencia con el mock:**

| | Mock (Mockito) | Fake |
|---|---|---|
| Guarda estado real | ❌ | ✅ |
| Verifica interacciones | ✅ | ❌ |
| Requiere configuración | `when(...)` | No |
| Útil para | Comportamiento esperado | Estado interno |
