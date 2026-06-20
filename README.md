# Lista de Tareas (To-Do List) con Flask

## Descripción

Aplicación web sencilla construida con **Flask** que permite gestionar una lista de tareas pendientes. Las tareas se almacenan en memoria mientras el servidor está corriendo (no requiere base de datos).

## Funciones que realiza el programa

- **Ver tareas (`/`)**: muestra la lista completa de tareas, indicando cuáles están completadas.
- **Agregar tarea (`/add`)**: recibe el texto de una nueva tarea desde un formulario y la añade a la lista.
- **Completar/deshacer tarea (`/complete/<id>`)**: alterna el estado de una tarea entre completada y pendiente.
- **Eliminar tarea (`/delete/<id>`)**: borra una tarea de la lista de forma permanente.

## Requisitos

- Python 3.8 o superior

## Instalación

```bash
pip install -r requirements.txt
```

## Ejecución

```bash
python app.py
```

Luego abre tu navegador en [http://127.0.0.1:5000](http://127.0.0.1:5000) de forma local 



## Estructura del proyecto

```
python_pro/
├── app.py              # Lógica principal y rutas de Flask
├── templates/
│   └── index.html      # Interfaz web (formulario y lista de tareas)
├── requirements.txt    # Dependencias del proyecto
├── Procfile             # Comando de arranque para el servidor de producción (Render)
└── README.md
```

## Despliegue gratuito (Render)

1. Sube el proyecto a un repositorio de GitHub (sin la carpeta `venv/`, ya excluida por `.gitignore`).
2. Crea una cuenta en [render.com](https://render.com) y selecciona **New > Web Service**.
3. Conecta tu repositorio de GitHub.
4. Configura:
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn app:app`
5. Despliega. Render te dará una URL pública (ej. `https://tu-proyecto.onrender.com`).

> Nota: en el plan gratuito, el servicio se "duerme" tras 15 minutos sin tráfico y demora unos segundos en despertar con la siguiente visita.
