# Pruebas de Sistema (HTTP)

Las pruebas de sistema validan el comportamiento del sistema completo
como **caja negra**, a través del endpoint `/register` expuesto vía REST.

---

## Configuración del servidor de pruebas

Spring Boot levanta un servidor HTTP real en un **puerto aleatorio**
para cada ejecución del test.

```java
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class RegistryControllerIT {

    @TestConfiguration
    static class TestBeans {
        @Bean
        public RegistryRepositoryPort registryRepositoryPort() throws Exception {
            String jdbc = "jdbc:h2:mem:itdb;DB_CLOSE_DELAY=-1";
            RegistryRepository repo = new RegistryRepository(jdbc);
            repo.initSchema();
            return repo;
        }

        @Bean
        public Registry registry(RegistryRepositoryPort port) {
            return new Registry(port);
        }
    }

    @Autowired
    private TestRestTemplate rest; // cliente HTTP para los tests
}
```

---

## Casos de prueba implementados

### Clase: [`RegistryControllerIT.java`](../src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java)

| #   | Método                                       | JSON enviado             | HTTP esperado | Body esperado    |
| --- | -------------------------------------------- | ------------------------ | ------------- | ---------------- |
| 1   | `shouldRegisterValidPerson`                  | `age:30, alive:true`     | 200           | `VALID`          |
| 2   | `shouldReturnDuplicatedOnSecondRegistration` | Mismo `id:200` dos veces | 200           | `DUPLICATED`     |
| 3   | `shouldReturnUnderageForMinor`               | `age:15`                 | 200           | `UNDERAGE`       |
| 4   | `shouldReturnDeadForDeceasedPerson`          | `alive:false`            | 200           | `DEAD`           |
| 5   | `shouldReturn400ForInvalidGender`            | `gender:"OTHER"`         | **400**       | mensaje de error |
| 6   | `shouldReturn400OrErrorForMalformedJson`     | JSON sin cerrar          | ≠ 200         | —                |
| 7   | `shouldReturnInvalidForZeroId`               | `id:0`                   | 200           | `INVALID`        |

---

## Ejemplos de prueba

![alt text](image.png)

### Registro exitoso

![alt text](image-1.png)

```java
@Test
public void shouldRegisterValidPerson() {
    String json = "{\"name\":\"Ana\",\"id\":100,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}";
    ResponseEntity<String> resp = post(json);

    assertEquals(HttpStatus.OK, resp.getStatusCode());
    assertEquals("VALID", resp.getBody());
}
```

### Entrada inválida → HTTP 400

```java
@Test
public void shouldReturn400ForInvalidGender() {
    // "OTHER" no existe en el enum Gender
    String json = "{\"name\":\"Laura\",\"id\":500,\"age\":20,\"gender\":\"OTHER\",\"alive\":true}";
    ResponseEntity<String> resp = post(json);

    assertEquals(HttpStatus.BAD_REQUEST, resp.getStatusCode());
}
```

---

## Corrección del Defecto 05

El controlador original devolvía **HTTP 500** ante un género inválido.
Se implementó `GlobalExceptionHandler` para convertir `IllegalArgumentException`
en **HTTP 400 Bad Request**:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> handleIllegalArgument(IllegalArgumentException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body("Dato inválido: " + ex.getMessage());
    }
}
```

---

## Verificación con curl (evidencia manual)

Puedes verificar el endpoint directamente desde la terminal mientras la app está corriendo:

```bash
# Registro válido
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","id":100,"age":30,"gender":"FEMALE","alive":true}'
# Respuesta esperada: VALID

# Género inválido
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Laura","id":500,"age":20,"gender":"OTHER","alive":true}'
# Respuesta esperada: HTTP 400
```

> ![imagen1](image1.png)
> ![imagen2](image2.png)
