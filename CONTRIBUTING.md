# 🤝 Contribución y configuración del proyecto

---

## ▶️ Cómo ejecutar el proyecto

### Requisitos previos

- Java 21 instalado
- PostgreSQL instalado y corriendo
- Maven instalado (o usar el wrapper incluido `./mvnw`)

### Pasos

1. Clona el repositorio:
```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
```

2. Configura la base de datos en `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/nombre_bbdd
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
```

3. Ejecuta la aplicación:
```bash
./mvnw spring-boot:run
```

4. La API estará disponible en:
```
http://localhost:8080
```

---

## 📁 Estructura del proyecto

```
src/
├── main/
│   ├── java/
│   │   └── com/ejemplo/quickstart/
│   │       ├── controller/      # Endpoints de la API REST
│   │       ├── service/         # Lógica de negocio
│   │       ├── repository/      # Acceso a base de datos
│   │       └── model/           # Entidades / modelos de datos
│   └── resources/
│       └── application.properties  # Configuración de la app
└── test/
    └── java/                    # Tests
```

---

## 🔀 Flujo de trabajo con Git

```
main        →  versión estable
dev         →  rama de integración
feature/*   →  desarrollo de funcionalidades
```

- Las ramas `feature/` se crean desde `dev`
- Se mergean a `dev` mediante Pull Request en GitHub
- Cuando `dev` está estable se mergea a `main`

### Ejemplo de flujo

```bash
# Crear rama feature desde dev
git checkout dev
git checkout -b feature/crear-usuario

# Trabajar, hacer commits...
git add .
git commit -m "Añado endpoint para crear usuario"

# Subir rama a GitHub
git push origin feature/crear-usuario

# Desde GitHub hacer PR a dev
# Una vez mergeado, borrar la rama en local
git branch -d feature/crear-usuario
```

---

## 📝 Convención de commits

Intenta seguir este formato para mantener el historial limpio:

| Prefijo     | Cuándo usarlo                              |
|-------------|--------------------------------------------|
| `feat:`     | Nueva funcionalidad                        |
| `fix:`      | Corrección de bug                          |
| `refactor:` | Mejora de código sin cambiar funcionalidad |
| `docs:`     | Cambios en documentación                   |
| `chore:`    | Tareas de mantenimiento                    |

Ejemplo: `feat: añado endpoint GET para listar usuarios`