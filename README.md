# Agenda de Contactos — FastAPI

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

API REST para gestión de una agenda de contactos, construida con FastAPI, SQLAlchemy y SQLite. Este proyecto forma parte de una serie donde se implementa el mismo sistema en distintos frameworks para comparar enfoques y patrones.

> 🔗 Ver también: [versión en Spring Boot (Java)](https://github.com/PabloIAIN/agenda-contactos-springboot) · [versión en React + Node.js](https://github.com/PabloIAIN/sistemas-de-contactos-react-y-node.js)

## Características

- CRUD completo de contactos
- Documentación automática con Swagger UI (`/docs`) y ReDoc (`/redoc`)
- Validación de datos con Pydantic
- ORM con SQLAlchemy y base de datos SQLite
- Estructura modular y clara

## Tecnologías

- **Python 3.10+**
- **FastAPI** como framework web
- **SQLAlchemy** como ORM
- **SQLite** como base de datos
- **Uvicorn** como servidor ASGI

## Instalación

```bash
# Clonar el repositorio
git clone https://github.com/PabloIAIN/agenda-contactos-fastapi.git
cd agenda-contactos-fastapi

# Crear entorno virtual e instalar dependencias
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt

# Ejecutar la aplicación
uvicorn app.main:app --reload
```

La API estará disponible en `http://localhost:8000`. La documentación interactiva en `http://localhost:8000/docs`.

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/contactos` | Listar todos los contactos |
| `GET` | `/contactos/{id}` | Obtener un contacto por ID |
| `POST` | `/contactos` | Crear un nuevo contacto |
| `PUT` | `/contactos/{id}` | Actualizar un contacto |
| `DELETE` | `/contactos/{id}` | Eliminar un contacto |

## Estructura

```
app/
├── main.py        # Punto de entrada y configuración de FastAPI
├── models.py      # Modelos SQLAlchemy
├── schemas.py     # Esquemas Pydantic (validación)
├── crud.py        # Operaciones de base de datos
└── database.py    # Conexión y sesión de SQLAlchemy
```

## Contexto

Proyecto desarrollado como ejercicio práctico para comparar la implementación de una misma API REST en diferentes lenguajes y frameworks. El objetivo es evaluar diferencias en verbosidad, convenciones, rendimiento y experiencia de desarrollo.
