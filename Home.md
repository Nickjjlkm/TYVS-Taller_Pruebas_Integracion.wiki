# Taller de Pruebas de Integración y Sistema

## Inicio
Sistema de registro de votantes (Registraduría). Entrega individual: Nicolás Salazar.

## Arquitectura limpia
domain → application → infrastructure → delivery (REST), con puertos y adaptadores. `Registry` depende de la interfaz `RegistryRepositoryPort`, no de la clase concreta, y por eso se puede probar con un mock o con H2 sin tocar el código de producción.

## Tipos de pruebas
- **Integración (H2):** [RegistryIT](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryIT.java) — Registry + RegistryRepository contra base real en memoria.
- **Mocks (Mockito):** [RegistryWithMockTest](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/application/usecase/RegistryWithMockTest.java) — aísla el caso de uso simulando el repositorio.
- **Sistema (HTTP):** [RegistryControllerIT](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_Integracion/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/registry/delivery/rest/RegistryControllerIT.java) — POST /register de punta a punta.
- **Testcontainers:** RegistryRepositoryPostgresIT — PostgreSQL real en Docker.
- **Pact:** contrato entre el servicio de certificados y la Registraduría, 3 interacciones.

`*Test.java` lo corre Surefire con `mvn test`; `*IT.java` lo corre Failsafe con `mvn verify`.

## Matriz de pruebas

| Caso | Entrada | Esperado | Tipo | Test |
|---|---|---|---|---|
| Persona válida | id=100, edad=30 | `VALID` | H2 | `RegistryIT.shouldRegisterValidPerson()` |
| Duplicado | id=100 dos veces | `DUPLICATED` | H2 | `RegistryIT.shouldPersistValidVoterAndRejectDuplicates()` |
| Menor de edad | edad=17 | `UNDERAGE` | H2 | `RegistryIT.shouldReturnUnderageAndPersistNothingWhenPersonIsMinor()` |
| Edad imposible | edad=-1 | `INVALID_AGE` | H2 | `RegistryIT.shouldReturnInvalidAgeAndPersistNothingWhenAgeIsNegative()` |
| Fallecido | alive=false | `DEAD` | H2 | `RegistryIT.shouldReturnDeadAndPersistNothingWhenPersonIsNotAlive()` |
| Duplicado sin BD | el mock dice que existe | `DUPLICATED`, sin `save` | Mock | `RegistryWithMockTest.shouldReturnDuplicatedWhenRepoSaysExists()` |
| Fallo de persistencia | el puerto lanza `SQLException` | `RegistryPersistenceException` | Mock | `RegistryWithMockTest.shouldWrapPersistenceFailure()` |
| Registro por HTTP | JSON válido | `200` + `VALID` | HTTP | `RegistryControllerIT.shouldRegisterValidPerson()` |
| Género inválido | gender="X" | `400` | HTTP | `RegistryControllerIT.shouldReturnBadRequestWhenGenderIsNotValid()` |
| Dialecto SQL | `SELECT "name"` | Resuelve en PostgreSQL, falla en H2 | Testcontainers | `RegistryRepositoryPostgresIT.shouldResolveQuotedLowercaseIdentifier()` |

## Resultados

<img width="1226" height="349" alt="Screenshot 2026-09-13 234840" src="https://github.com/user-attachments/assets/7219e71d-8fbf-45dc-8264-3c2c7af85c75" />

<img width="1222" height="413" alt="Screenshot 2026-09-13 234825" src="https://github.com/user-attachments/assets/248f660e-7eed-409b-82cf-de846f6d1327" />

## Defectos
Registrados en [defectos.md](https://github.com/Nickjjlkm/TYVS-Taller_Pruebas_Integracion/blob/main/defectos.md). El principal: un JSON sin el campo `name` devuelve 503 en vez de 400, porque `PersonDTO` no valida y el null llega hasta el INSERT.

## Conclusiones técnicas
Los mocks y H2 responden preguntas distintas: el mock verifica que el caso de uso colabora bien (llamó a `save`), H2 verifica que los datos realmente quedaron guardados. Un mock nunca detecta un `INSERT` mal escrito.

Lo más difícil no fue escribir las pruebas sino confiar en ellas. H2 pliega los identificadores a mayúsculas y PostgreSQL a minúsculas, así que una prueba verde contra H2 no garantiza nada sobre producción. Por eso Testcontainers.

De CI aprendí que un pipeline puede estar verde sin haber probado nada: excluir `junit-vintage-engine` deja `Tests run: 0` sin dar error.
