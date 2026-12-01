# 3. Modelo de datos

Responsable: Sergio Rubio

## Entidades previstas

- **Profesor**: id, nombre, apellidos, email.
- **Grupo**: id, nombre (por ejemplo, 1º DAM).
- **FranjaHoraria**: id, día de la semana, hora de inicio, hora de fin.
- **Ausencia**: id, profesor, fecha, franja horaria.
- **Tarea**: id, ausencia, grupo, descripción.
- **Guardia**: id, ausencia, grupo, profesor de guardia.

*Pendiente: relaciones y diagrama entidad-relación (guardar la imagen en `docs/img/`).*
