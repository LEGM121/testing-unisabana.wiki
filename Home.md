Wiki del Taller de Pruebas Unitarias

## 1. Inicio

**Dominio**: Elegibilidad para Licencias de Conducción en Colombia.
El presente ejercicio tiene como finalidad validar los requisitos minimos establecidos en Colombia para la obtención de una licencia de conducción para automóviles. Para ello, se desarrolló un validador de licencias de conducción que aplica las principales reglas de negocio definidas para determinar si una persona es apta para obtener este documento.
Las validaciones implementadas consideran los siguientes criterios:
•	Edad mínima de 16 años para obtener una licencia de conducción regular.
•	Edad mínima de 23 años para obtener una licencia destinada al servicio público.
•	Edad máxima permitida de 80 años.
•	No presentar discapacidad visual severa que impida una conducción segura.
•	No contar con antecedentes penales graves que inhabiliten la obtención de la licencia.


**Alcance del taller**:
- Validar reglas de edad mínima, edad máxima y tipo de licencia.
- Evaluar discapacidad visual y antecedentes penales.
- Asegurar elegibilidad con pruebas unitarias de alta cobertura.

**Equipo**:
- Luis Eduardo Gonzalez Mejia

## 2. TDD (Red → Green → Refactor)

### Historia TDD

1. **Iteración 1 (Red)**: Crear un test que rechace una solicitud de licencia para una persona menor de 16 años.
2. **Iteración 2 (Green)**: Implementar la validación mínima de edad en `DriverLicense` para devolver rechazo cuando `age < 16`.
3. **Iteración 3 (Refactor)**: Extraer constantes como `MINIMUM_REGULAR_AGE`, `MINIMUM_PUBLIC_SERVICE_AGE` y mejorar la legibilidad.
4. **Iteración 4 (Green/Refactor)**: Agregar reglas adicionales para licencia de servicio público, discapacidades y antecedentes penales.
### Ejemplos de tests generados por TDD

- `shouldRejectChildrenUnder16`
- `shouldAllowRestrictedLicenseForAdolescents`
- `shouldRejectPublicServiceUnder23`
- `shouldRejectWithSevereEyeDisability`
- `shouldRejectWithCriminalRecords`

> El proceso siguió el ciclo Red → Green → Refactor en cada regla de negocio clave.

## 3. Patrón AAA (Arrange–Act–Assert)

### Pautas usadas

- **Arrange**: preparar los datos y el estado inicial.
- **Act**: ejecutar la operación bajo prueba.
- **Assert**: verificar el resultado esperado.

### Ejemplo

```java
@Test
@DisplayName("Should retrieve all driver attributes correctly")
void shouldRetrieveAllAttributes() {
    // ARRANGE
    DriverLicense person = new DriverLicense("1001", "Juan Pérez García", 25,
                                            false, false, 0, "REGULAR");

    // ACT
    String name = person.getFullName();

    // ASSERT
    assertThat(name).isEqualTo("Juan Pérez García");
}
```

## 4. Clases de Equivalencia y Valores Límite

### Clases de equivalencia

| Clase | Rango | Comportamiento esperado | Test |
|------|-------|-------------------------|------|
| TOO_YOUNG | < 16 | Rechazo inmediato | `shouldRejectChildrenUnder16` |
| ADOLESCENT | 16-17 | Licencia restringida regular permitida | `shouldAllowRestrictedLicenseForAdolescents` |
| YOUNG_ADULT | 18-22 | Licencia regular permitida, servicio público rechazado | `shouldAllowYoungAdults` |
| ADULT | 23-64 | Licencia regular y servicio público permitidos | `shouldAllowFullLicenseAdults` |
| SENIOR | 65-80 | Licencia permitida con renovación | `shouldAllowSeniorsWithRenewal` |
| TOO_OLD | > 80 | Rechazo por edad máxima | `shouldRejectOver80Years` |

### Valores límite

| Límite | Valor | Resultado esperado | Test |
|--------|-------|-------------------|------|
| 16 | 15 / 16 | Rechazo antes de 16; aprobado restringido a los 16 | `boundaryValue_Age15`, `boundaryValue_Age16` |
| 23 | 22 / 23 | Rechazo servicio público antes de 23; aprobado a los 23 | `boundaryValue_Age22`, `boundaryValue_Age23` |
| 80 | 80 / 81 | Aceptado hasta 80; rechazado a 81 | `boundaryValue_Age80`, `boundaryValue_Age81` |

## 5. BDD (Given–When–Then)

### Escenarios clave

- **Given** un joven de 15 años
  - **When** solicita licencia regular
  - **Then** es rechazado
  - Test: `shouldRejectChildrenUnder16`

- **Given** un adolescente de 16 años
  - **When** solicita licencia regular
  - **Then** recibe licencia restringida
  - Test: `shouldAllowRestrictedLicenseForAdolescents`

- **Given** una persona de 22 años
  - **When** solicita licencia de servicio público
  - **Then** se rechaza la solicitud y `yearsUntilPublicService()` devuelve 1
  - Test: `shouldRejectPublicServiceUnder23`

- **Given** una persona de 23 años
  - **When** solicita licencia de servicio público
  - **Then** la solicitud se aprueba
  - Test: `shouldApprovePublicService23Years`

- **Given** una persona con discapacidad visual severa
  - **When** verifica elegibilidad
  - **Then** es rechazada
  - Test: `shouldRejectWithSevereEyeDisability`

- **Given** una persona con antecedentes penales graves
  - **When** verifica elegibilidad
  - **Then** es rechazada
  - Test: `shouldRejectWithCriminalRecords`

## 6. Resultados

### Ejecución local

- Ejecutar todas las pruebas:
  - `mvn clean test`
- Ejecutar una prueba específica:
  - `mvn -Dtest=DriverLicenseTest#shouldRejectPublicServiceUnder23 test`
- Generar reporte JaCoCo:
  - `mvn clean test jacoco:report`

### Cobertura y evidencia

- Reporte HTML en: `target/site/jacoco/index.html`
- Captura disponible en: `docs/jacoco-overview.png`

### Conclusiones técnicas

- La implementación cubre las reglas de negocio clave para la licencia de conducción.
- Se aplicaron TDD, BDD y patrón AAA en la construcción de los tests.
- La estrategia de pruebas incluye clases de equivalencia, valores límite y escenarios de rechazo/aceptación.

## 7. Enlaces al código

- `src/main/java/com/unisabana/domain/DriverLicense.java`
- `src/test/java/com/unisabana/domain/DriverLicenseTest.java`
- `README.md`
- `BDD-Scenarios.md`
- `Equivalence-Classes.md`
- `TDD-HISTORY.md`
- `Results.md`

capturas pruebas
<img width="921" height="580" alt="image" src="https://github.com/user-attachments/assets/d7260170-7f68-462a-a54d-ae2dd9453a1e" /![alt](url)>
<img width="921" height="563" alt="image" src="https://github.com/user-attachments/assets/cdcf124e-3952-4622-b30f-7bcfc7baa15e" />
 
<img width="921" height="558" alt="image" src="https://github.com/user-attachments/assets/e0f2ff5c-7d80-43b0-b3d8-2e4b714bad50" />
<img width="921" height="581" alt="image" src="https://github.com/user-attachments/assets/83747a30-3b93-4e23-80f2-d9678746b115" />
<img width="921" height="254" alt="image" src="https://github.com/user-attachments/assets/b9489571-9b20-4158-a987-02cdebc4207f" />
<img width="921" height="591" alt="image" src="https://github.com/user-attachments/assets/2e2a4030-b7ea-4df9-ba4e-bc2c942d1ff6" />
<img width="921" height="591" alt="image" src="https://github.com/user-attachments/assets/6fe4c585-9004-44b0-b05a-017e7f3a38bb" />
<img width="1548" height="1002" alt="image" src="https://github.com/user-attachments/assets/a6ce09c5-a29c-43f0-af0c-ee4ed19c4cbc" />
<img width="1560" height="997" alt="image" src="https://github.com/user-attachments/assets/1b0dece5-ae6b-4a13-a253-503c1c069b5e" />
<img width="1567" height="970" alt="image" src="https://github.com/user-attachments/assets/5cc0a632-36d6-4557-8cd7-61039085ee23" />
<img width="1562" height="983" alt="image" src="https://github.com/user-attachments/assets/cc375b8f-0f63-41a4-b5e5-e620e1ae0f01" />





 
 

 
Si edad esta un rango 150
 

Edad negativa
 
Rechaza menores de 16
 
Al igual que los demás test que se declararon
BDD
 










