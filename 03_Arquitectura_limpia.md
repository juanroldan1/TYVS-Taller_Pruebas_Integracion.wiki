# Arquitectura Limpia

El proyecto sigue los principios de **Arquitectura Limpia (Clean Architecture)**,
organizando el código en capas con responsabilidades bien definidas y sin dependencias
hacia el exterior desde el dominio.

---

## Diagrama de capas

```
┌─────────────────────────────────────────────────────────┐
│                      DELIVERY                           │
│         (RegistryController, GlobalExceptionHandler)    │
│              Expone el sistema vía REST HTTP             │
├─────────────────────────────────────────────────────────┤
│                    APPLICATION                          │
│            (Registry, RegistryRepositoryPort)           │
│         Coordina los casos de uso del negocio           │
├─────────────────────────────────────────────────────────┤
│                      DOMAIN                             │
│          (Person, Gender, RegisterResult)               │
│     Contiene las reglas de negocio puras — sin deps     │
├─────────────────────────────────────────────────────────┤
│                  INFRASTRUCTURE                         │
│         (RegistryRepository, RegistryRecord)            │
│    Implementa la persistencia real (H2 / JDBC)          │
└─────────────────────────────────────────────────────────┘
```

---

## Descripción de cada capa

### `domain`
Contiene los modelos del negocio (`Person`, `Gender`, `RegisterResult`).
**No depende de ninguna otra capa.** Es el núcleo del sistema.

### `application`
Define el caso de uso principal (`Registry`) y el puerto de salida
(`RegistryRepositoryPort`). Depende solo del dominio.
La interfaz `RegistryRepositoryPort` desacopla la lógica de negocio
de la implementación concreta de la BD.

### `infrastructure`
Implementa `RegistryRepositoryPort` usando JDBC y H2.
`RegistryRepository` hace los INSERT, SELECT y DELETE reales.

### `delivery`
Expone el sistema al exterior vía HTTP REST (`RegistryController`).
Transforma los DTOs (`PersonDTO`) en objetos de dominio (`Person`)
y delega al caso de uso.

---

## Flujo de una petición

```
Cliente HTTP
    │
    ▼
RegistryController       ← delivery
    │  convierte DTO → Person
    ▼
Registry.registerVoter() ← application
    │  valida reglas de negocio
    ▼
RegistryRepositoryPort   ← application (puerto)
    │
    ▼
RegistryRepository       ← infrastructure
    │  INSERT / SELECT en H2
    ▼
Base de datos H2
```

---

## Estructura de paquetes

```
src/main/java/edu/unisabana/tyvs/registry/
 ├── domain/model/              → Person, Gender, RegisterResult
 ├── application/
 │   ├── usecase/               → Registry
 │   └── port/out/              → RegistryRepositoryPort
 ├── infrastructure/persistence/→ RegistryRepository, RegistryRecord
 ├── delivery/rest/             → RegistryController, GlobalExceptionHandler
 └── config/                    → RegistryConfig

src/test/java/edu/unisabana/tyvs/registry/
 ├── application/usecase/       → RegistryTest, RegistryWithMockTest
 │                                FakeRepository, RegistryWithFakeRepoTest
 └── delivery/rest/             → RegistryControllerIT
```
