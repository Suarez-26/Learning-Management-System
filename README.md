# 📚Learning Management System

Prototipo de un sistema de gestión de aprendizaje para la Institución ABC. El catálogo permite explorar cursos sin una cuenta. El panel administrativo de demostración permite practicar la gestión de cursos, docentes, módulos y lecciones.



## 🌐Demo en vivo

[Ver Learning Management System en vivo](https://sunny-meringue-202d8e.netlify.app/)

> **Nota sobre la demo en Netlify:** El sitio publicado sirve actualmente una captura estática anterior (commit `f08e4e45`, con cuenta de demostración `admin@abc.edu.co / admin123`), ya que este repositorio no tiene despliegue automático conectado por webhook a Netlify. Para probar la versión más reciente de `main` (con cuenta ficticia `admin@example.com / admin123`), ejecuta los pasos de instalación local indicados abajo.

![Catálogo del LMS con tres cursos de demostración](docs/catalogo.jpg)



## Características principales

- 🏠 **Catálogo público** de cursos, con sus docentes y módulos.
- 🔐 **Acceso administrativo de demostración** y panel con un resumen de contenidos.
- **Panel de docentes** para crear, editar, consultar y eliminar registros.
- **Panel de cursos, módulos y lecciones** para organizar contenidos y recursos.
- **Diseño adaptable** para escritorio y móvil.
- 💾 **Persistencia local** mediante `localStorage`. El navegador carga datos ficticios en la primera visita.



## Estructura de proyecto

```txt

📁 Learning-Management-System
│
├── 📁 css
│   ├── layout.css
│   ├── login.css
│   ├── sections.css
│   └── styles.css
│
├── 📁 scripts
│   ├── admins.js
│   ├── auth.js
│   ├── cursos.js
│   ├── dashboard.js
│   ├── data.js
│   ├── delete.js
│   ├── docentes.js
│   └── modulos.js
│
├── 📁 docs
│   └── catalogo.jpg
├── index.html
└── README.md

```



## Tecnologías utilizadas



| Tecnología | Uso |
| :--- | :--- |
| **HTML5 / CSS3** | Estructura, diseño y adaptación a pantallas pequeñas |
| **JavaScript** | Navegación, búsqueda y gestión de registros |
| **localStorage** | Datos de muestra y cambios guardados en el navegador |



## Instalación y ejecución



### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/Suarez-26/Learning-Management-System.git
cd Learning-Management-System
```

### 2️⃣ Servir los archivos

```bash
python -m http.server 8000
```

También puedes servir la carpeta con **Live Server** en VS Code. La aplicación usa archivos estáticos y `localStorage`.

### 3️⃣ Abrir el proyecto

Abre [localhost:8000](http://localhost:8000) y explora el catálogo. En una sesión nueva aparecen tres cursos, tres docentes y una cuenta administrativa ficticia.

### 4️⃣ Probar el panel

1. Selecciona **Acceso Administrativo** e inicia sesión con `admin@example.com` y `admin123`.
2. En **Cursos**, crea un curso de prueba con un código, un nombre, una descripción y un docente.
3. Vuelve al catálogo público y recarga la página. El curso debe seguir apareciendo.

> El acceso se valida en el navegador y sirve para demostrar la interfaz. Usa datos ficticios. Si ya tienes datos guardados de otra visita, prueba en una ventana privada para cargar los ejemplos desde cero.



## 🧾 Licencia



Este proyecto fue desarrollado con fines académicos. Puedes usarlo, modificarlo y adaptarlo libremente citando al autor original.

## 👨‍💻 Autor

**Santiago Suarez**

- 📧 Email: [santiago.suarezh26@gmail.com](mailto:santiago.suarezh26@gmail.com)
- 🐙 GitHub: [Suarez-26](https://github.com/Suarez-26)
- 💼 LinkedIn: [Santiago Suarez](https://www.linkedin.com/in/santiago-suarez-hern%C3%A1ndez-9303a6382/)
- 🌐 Portafolio: [Ver sitio](https://profileweb1.netlify.app/)

