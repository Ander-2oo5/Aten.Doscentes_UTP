# 📚 Sistema de Atención a Docentes — UTP (PHP)

Aplicación web en **PHP** para la gestión de atención y reservas de citas para docentes, con autenticación de usuarios, registro, recuperación de contraseña y panel de solicitudes.

---

## 🏗️ Flujo de la Aplicación

```mermaid
flowchart LR
    A[Login.php / Registro.html] --> B[Principal.php<br/>Panel Principal]
    B --> C[Formulario.php<br/>Registro de Reserva]
    C --> D[actionFormulario.php<br/>Persistencia]
    B --> E[CerrarSesion.php]
```

## ✨ Funcionalidades Principales
- **Gestión de usuarios:** Inicio de sesión (`Login.php`), registro (`registro.php`), recuperación de acceso (`Contraseña.php`) y cierre de sesión seguro (`CerrarSesion.php`).
- **Módulo de reservas y atención:** Formulario de registro de solicitudes (`Formulario.php` y `actionFormulario.php`) con almacenamiento estructurado.
- **Interfaz web:** Maquetación en **HTML5 y CSS3** con recursos gráficos integrados.

## 🛠️ Stack Técnico
`PHP` · `HTML5` · `CSS3` · `Sesiones HTTP` · `XAMPP / Apache`

## ⚙️ Ejecución Local (XAMPP)

```bash
# 1. Clonar dentro de la carpeta htdocs de XAMPP
git clone https://github.com/Ander-2oo5/Aten.Doscentes_UTP.git

# 2. Iniciar Apache desde el Panel de Control de XAMPP
# 3. Abrir en el navegador:
# http://localhost/Aten.Doscentes_UTP/Login.php
```

## 👤 Autor
**Andersson Jaren Flores Ruiz** — Egresado de Ingeniería de Sistemas | Full Stack Developer & Data Analyst  
🌐 [andersonfloresruiz.vercel.app](https://andersonfloresruiz.vercel.app) · 🐙 [github.com/Ander-2oo5](https://github.com/Ander-2oo5)
