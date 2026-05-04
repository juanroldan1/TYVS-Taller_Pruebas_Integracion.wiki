# Resultados y Cobertura (JaCoCo)

## Generar el reporte

```bash
mvn clean verify
```

El reporte queda en:

```
target/site/jacoco/index.html
```

Ábrelo con cualquier navegador para ver la cobertura detallada por clase y método.

---

.

---

## Clases no cubiertas o con cobertura parcial

| Clase                 | Motivo                                                   |
| --------------------- | -------------------------------------------------------- |
| `RegistryConfig`      | Configuración comentada; no se usa en pruebas.           |
| `RegistryApplication` | Punto de entrada Spring Boot; no tiene lógica testeable. |

---

## Análisis de cobertura

Las pruebas cubren todos los flujos del caso de uso `Registry`:

- Camino feliz (VALID) → verificado en H2 y HTTP.
- Caminos de error (DUPLICATED, UNDERAGE, DEAD, INVALID) → verificados en H2, Mockito y HTTP.
- Manejo de excepciones de persistencia → verificado en Mockito con `thenThrow`.
- Manejo de errores HTTP → verificado en `RegistryControllerIT` con género inválido y JSON malformado.

---

# Matriz de Pruebas de Integración

| #   | Caso                           | Entrada                      | Resultado esperado                  | Tipo | Clase de test                                                         |
| --- | ------------------------------ | ---------------------------- | ----------------------------------- | ---- | --------------------------------------------------------------------- |
| 1   | Persona válida                 | `id=100, age=30, alive=true` | `VALID`                             | H2   | `RegistryTest.shouldRegisterValidPerson`                              |
| 2   | Persona duplicada              | Mismo `id=200` dos veces     | `DUPLICATED`                        | H2   | `RegistryTest.shouldPersistValidVoterAndRejectDuplicates`             |
| 3   | Menor de edad                  | `age=17`                     | `UNDERAGE`                          | H2   | `RegistryTest.shouldRejectUnderagePerson`                             |
| 4   | Borde: 18 años                 | `age=18`                     | `VALID`                             | H2   | `RegistryTest.shouldAcceptPersonWithExactly18Years`                   |
| 5   | Persona fallecida              | `alive=false`                | `DEAD`                              | H2   | `RegistryTest.shouldRejectDeadPerson`                                 |
| 6   | ID = 0                         | `id=0`                       | `INVALID`                           | H2   | `RegistryTest.shouldRejectPersonWithZeroId`                           |
| 7   | ID negativo                    | `id=-5`                      | `INVALID`                           | H2   | `RegistryTest.shouldRejectPersonWithNegativeId`                       |
| 8   | Persona null                   | `null`                       | `INVALID`                           | H2   | `RegistryTest.shouldRejectNullPerson`                                 |
| 9   | Múltiples válidos              | `id=601`, `id=602`           | `VALID`, `VALID`                    | H2   | `RegistryTest.shouldRegisterMultipleValidPersons`                     |
| 10  | BD inaccesible                 | URL inválida                 | `IllegalStateException`             | H2   | `RegistryTest.shouldThrowWhenDatabaseIsUnreachable`                   |
| 11  | Duplicado (mock)               | `existsById(7)=true`         | `DUPLICATED` + `never().save()`     | Mock | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists`       |
| 12  | Válido (mock)                  | `existsById(10)=false`       | `VALID` + `times(1).save()`         | Mock | `RegistryWithMockTest.shouldCallSaveWhenPersonIsValid`                |
| 13  | DEAD sin repo (mock)           | `alive=false`                | `DEAD` + `never().existsById()`     | Mock | `RegistryWithMockTest.shouldReturnDeadWithoutAccessingRepo`           |
| 14  | UNDERAGE sin repo (mock)       | `age=15`                     | `UNDERAGE` + `verifyNoInteractions` | Mock | `RegistryWithMockTest.shouldReturnUnderageWithoutAccessingRepo`       |
| 15  | Error en `save()` (mock)       | `thenThrow(SQLException)`    | `IllegalStateException`             | Mock | `RegistryWithMockTest.shouldPropagateExceptionWhenSaveFails`          |
| 16  | Error en `existsById()` (mock) | `thenThrow(SQLException)`    | `IllegalStateException`             | Mock | `RegistryWithMockTest.shouldPropagateExceptionWhenExistsByIdFails`    |
| 17  | ID=0 sin repo (mock)           | `id=0`                       | `INVALID` + `verifyNoInteractions`  | Mock | `RegistryWithMockTest.shouldReturnInvalidForZeroIdWithoutHittingRepo` |
| 18  | Registro válido HTTP           | `POST /register` edad=30     | `200 VALID`                         | HTTP | `RegistryControllerIT.shouldRegisterValidPerson`                      |
| 19  | Duplicado HTTP                 | Mismo `id=200` × 2           | `200 DUPLICATED`                    | HTTP | `RegistryControllerIT.shouldReturnDuplicatedOnSecondRegistration`     |
| 20  | Menor HTTP                     | `age=15`                     | `200 UNDERAGE`                      | HTTP | `RegistryControllerIT.shouldReturnUnderageForMinor`                   |
| 21  | Fallecido HTTP                 | `alive=false`                | `200 DEAD`                          | HTTP | `RegistryControllerIT.shouldReturnDeadForDeceasedPerson`              |
| 22  | Género inválido HTTP           | `gender="OTHER"`             | `400`                               | HTTP | `RegistryControllerIT.shouldReturn400ForInvalidGender`                |
| 23  | JSON malformado HTTP           | JSON sin cerrar              | `≠ 200`                             | HTTP | `RegistryControllerIT.shouldReturn400OrErrorForMalformedJson`         |
| 24  | ID=0 HTTP                      | `id=0`                       | `200 INVALID`                       | HTTP | `RegistryControllerIT.shouldReturnInvalidForZeroId`                   |
