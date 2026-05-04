# Conclusiones Técnicas y Reflexión Final

## Conclusiones técnicas

### 1. La arquitectura limpia facilita las pruebas

Al separar el sistema en capas (`domain`, `application`, `infrastructure`, `delivery`),
cada capa puede probarse de forma independiente:
- El dominio se prueba sin BD y sin HTTP.
- El caso de uso se prueba con H2 o con mocks, sin levantar el servidor.
- El controlador se prueba con HTTP real sin conocer la implementación interna.

### 2. H2 vs Mockito: herramientas complementarias

| Situación | Herramienta recomendada |
|-----------|------------------------|
| Validar que los datos se persisten realmente | H2 |
| Validar que el caso de uso NO llama al repo cuando no debe | Mockito (`never()`) |
| Detectar errores de integración entre capas | H2 |
| Probar manejo de excepciones de BD | Mockito (`thenThrow`) |
| Pruebas muy rápidas sin infraestructura | Mockito |

### 3. Las pruebas de sistema detectaron defectos reales

La prueba `shouldReturn400ForInvalidGender` reveló el **Defecto 05**:
el sistema devolvía HTTP 500 ante un género inválido en lugar de 400.
Esto fue corregido con `GlobalExceptionHandler`, que convierte
`IllegalArgumentException` en una respuesta HTTP 400 controlada.

### 4. El patrón AAA mejora la legibilidad

Estructurar cada prueba en **Arrange – Act – Assert** hace que:
- Sea claro qué se configura, qué se ejecuta y qué se verifica.
- Sea más fácil detectar la causa de un fallo.
- El código de prueba sea autodocumentado.

---

## Reflexión final

### ¿Qué capas fueron más difíciles de probar y por qué?

La capa de `infrastructure` fue la más difícil de probar de forma aislada,
porque depende directamente de JDBC. Para probarla sin una BD externa
fue necesario usar H2, configurar el esquema manualmente (`initSchema()`)
y limpiar los datos entre pruebas (`deleteAll()`).

La capa `delivery` también presentó dificultad porque requiere levantar
un servidor HTTP completo (`RANDOM_PORT`), lo que hace las pruebas más lentas
y dependientes de la configuración de Spring Boot.

### ¿Qué beneficios tiene usar mocks frente a H2 o BD real?

Los mocks son significativamente más rápidos porque no hacen I/O.
Permiten simular condiciones difíciles de reproducir en una BD real
(como una excepción de conexión), y son ideales para verificar
el comportamiento exacto de las interacciones entre objetos.
Sin embargo, no garantizan que la integración real funcione;
para eso sigue siendo necesario H2 o una BD real.

### ¿Cómo mejoraría el diseño de `RegistryController` o `RegistryRepository`?

- **`RegistryController`:** agregar validación con `@Valid` y `@NotNull`
  en `PersonDTO` para rechazar entradas incompletas antes de llegar al caso de uso,
  retornando errores HTTP descriptivos de forma automática.

- **`RegistryRepository`:** extraer la URL JDBC a configuración externa
  (`application.properties`) en lugar de recibirla como parámetro del constructor,
  facilitando la configuración en distintos ambientes (dev, test, prod).

### ¿Qué aprendiste sobre integración continua (CI)?

Ejecutar `mvn clean verify` en cada commit garantiza que ningún cambio
rompa las pruebas existentes. JaCoCo integrado en el pipeline permite
mantener un umbral mínimo de cobertura y detectar código no cubierto
antes de hacer merge. Esto reduce el costo de encontrar defectos,
ya que detectarlos en CI es mucho más barato que encontrarlos en producción.

---

## Recursos consultados

- *Clean Architecture* — Robert C. Martin
- Documentación oficial de [Mockito](https://site.mockito.org/)
- [Spring Boot Test Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.testing)
- [JaCoCo Coverage Tool](https://www.jacoco.org/jacoco/)
