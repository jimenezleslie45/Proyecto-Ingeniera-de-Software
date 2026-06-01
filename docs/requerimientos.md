# Proyecto Final – Ingeniería de Software (Task Manager)

## 1. Descripción del sistema
La aplicación web **Task Manager** permite a los usuarios registrarse e iniciar sesión mediante autenticación basada en **JWT**. Cada usuario puede crear, ver, actualizar y eliminar tareas. Las tareas se almacenan de forma persistente en una base de datos **PostgreSQL** usando **Prisma ORM**. El sistema expone una **API REST** funcional para consumir desde el frontend y contiene un flujo de despliegue moderno con **CI/CD** y demostración de **Blue-Green Deployment** usando **Docker + Nginx**.

---

## 2. Requerimientos funcionales (mínimo 5)
1. **Registro de usuarios**: el sistema debe permitir registrar usuarios con correo y contraseña, almacenando contraseñas de forma hasheada.
2. **Inicio de sesión**: el sistema debe permitir iniciar sesión y emitir un **token JWT** con expiración.
3. **Autenticación y autorización**: las operaciones de tareas deben requerir un token válido y solo acceder a tareas del usuario autenticado.
4. **CRUD de tareas**:
   - Crear tareas (título obligatorio, descripción opcional).
   - Listar tareas ordenadas por fecha de creación.
   - Actualizar tareas (título, descripción, estado completada).
   - Eliminar tareas.
5. **Persistencia de datos**: el sistema debe almacenar usuarios y tareas en PostgreSQL mediante migraciones gestionadas por Prisma.
6. **Health check**: el backend debe exponer un endpoint `GET /health` para ver el estado del servicio y apoyar la validación en Blue-Green.

---

## 3. Requerimientos no funcionales (mínimo 2)
1. **Seguridad**: las contraseñas no deben almacenarse en texto plano; deben guardarse hasheadas (bcrypt) y la API debe usar JWT para proteger endpoints.
2. **Disponibilidad / resiliencia del despliegue**: el despliegue Blue-Green debe minimizar o evitar downtime validando primero el ambiente green y luego realizando el swap de tráfico.

---

## 4. Historias de usuario (mínimo 2)
1. **Como usuario nuevo**, quiero registrarme con mi correo y contraseña, para poder acceder a mi cuenta y administrar mis tareas.
2. **Como usuario autenticado**, quiero crear y gestionar mis tareas, para mantener organizadas mis actividades y marcar cuáles ya completé.
3. **Como usuario**, quiero que el sistema valide la salud del servicio antes del swap (Blue-Green), para asegurar que al cambiar a una nueva versión no se afecte la disponibilidad.

---

## 5. Entregables sugeridos para la presentación (checklist)
- Captura de login/registro y pantalla del dashboard.
- Evidencia de Git: ramas usadas y commits descriptivos.
- Evidencia de CI/CD: captura del workflow y logs básicos.
- Evidencia Blue-Green: capturas antes del swap, green saludable y después del swap.
- Explicación breve del proceso Blue-Green (validación y swap de tráfico con Nginx). 

