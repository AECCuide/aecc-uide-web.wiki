## **Campos del Formulario**  
| **Campo**                        | **Tipo de Dato** | **Tipo de Campo**       | **Descripción**                                                                 | **Validación/Formato**                     |
|-----------------------------------|------------------|-------------------------|-------------------------------------------------------------------------------|--------------------------------------------|
| **Nombre completo**              | `String`         | **Pregunta abierta**    | Nombre completo del estudiante (sin abreviaciones).                           | Solo letras y espacios (ej: "Ana Pérez").  |
| **Semestre/Año académico**       | `String`         | **Lista desplegable**   | Periodo académico actual.                                                    | Opciones: "1er Semestre", "2do Semestre", etc. |
| **Correo electrónico institucional** | `String`     | **Pregunta abierta**    | Correo válido de la Universidad IDE.                                         | Terminar en `@uide.edu.ec`.                |
| **Teléfono de contacto**         | `String`         | **Pregunta abierta**    | Número móvil ecuatoriano.                                                    | Formato: `09[0-9]{8}` (ej: `0987654321`).  |


---

## **Ejemplo en JSON**  
```json
{
  "estudiante": {
    "name": "María Fernanda López",
    "semester": "6",
    "email": "maria.lopez@uide.edu.ec",
    "phone": "0987654321"
  }
}
```