<div align="center">
  <img src="docs/assets/logo.svg" width="96" alt="Logo de ClubGest" />
  <h1>ClubGest</h1>
  <p><b>Visor de escritorio (solo lectura) de los registros de un club Rotary guardados en SQL Server.</b></p>
  <img src="https://img.shields.io/badge/estado-visor%20de%20solo%20lectura-orange?style=for-the-badge" alt="Estado: visor de solo lectura" />
  <img src="https://img.shields.io/badge/.NET%20Framework-4.7.2-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET Framework 4.7.2" />
  <img src="https://img.shields.io/badge/BD-SQL%20Server-CC2927?style=for-the-badge" alt="SQL Server" />
  <img src="https://img.shields.io/badge/tests-20%20pasan-2ea44f?style=for-the-badge" alt="20 tests" />
  <br />
  <img src="https://github.com/Luiss2080/ClubGest/actions/workflows/ci.yml/badge.svg" alt="CI" />
  <p>
    <a href="#-inicio-rápido">Inicio rápido</a> ·
    <a href="#-características">Características</a> ·
    <a href="#-arquitectura">Arquitectura</a> ·
    <a href="#-pruebas">Pruebas</a> ·
    <a href="#-lo-que-todavía-no-existe">Limitaciones</a>
  </p>
</div>

ClubGest es una aplicación **Windows Forms** que **consulta** proyectos, eventos, recursos, finanzas, voluntarios, socios y beneficiarios de una base `BD_ROTARY` en SQL Server, ejecutando procedimientos almacenados `SPMOSTRAR...` y mostrando el resultado en una grilla. **No** inserta, modifica ni elimina datos: los botones *Guardar*, *Editar* y *Eliminar* existen en el diseño de las ventanas pero no tienen lógica asociada.

## 🎬 Vista rápida

Capturas con la base de `BD_ROTARY.bak` restaurada. No se muestran las pantallas de socios, voluntarios ni beneficiarios porque contienen datos de personas.

<p align="center">
  <img src="docs/screenshots/bienvenida.jpg" width="850" alt="Menú principal" /><br/>
  <sub>Menú principal</sub>
</p>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/proyecto.jpg" width="420" alt="Proyectos" /><br/><sub>Proyectos</sub></td>
    <td align="center"><img src="docs/screenshots/eventos.jpg" width="420" alt="Eventos" /><br/><sub>Eventos</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/finanzas.jpg" width="420" alt="Finanzas" /><br/><sub>Finanzas</sub></td>
    <td align="center"><img src="docs/screenshots/recursos.jpg" width="420" alt="Recursos" /><br/><sub>Recursos</sub></td>
  </tr>
</table>

Flujo de uso:

```text
Program -> FrmBienvenida (menú principal)
  -> abre una ventana Frm* como diálogo (Proyectos, Eventos, Recursos,
     Finanzas, Voluntarios, Socios o Beneficiarios)
  -> Cargador ejecuta el procedimiento almacenado SPMOSTRAR...
  -> el resultado se muestra en la grilla
  -> si la BD no responde: mensaje comprensible, la app no se cierra
```

## ✨ Características

| Ventana | Procedimiento almacenado |
|---|---|
| Proyectos (`FrmProyecto`) | `SPMOSTRARPROYECTO` |
| Eventos (`FrmEventos`) | `SPMOSTRAREVENTO` |
| Recursos (`FrmRecursos`) | `SPMOSTRARRECURSOS` |
| Finanzas (`FrmFinanzas`) | `SPMOSTRARFINANZASS` |
| Voluntarios (`FrmVoluntarios`) | `SPMOSTRARVOLUNTARIOS` |
| Socios (`FrmSocios`) | `SPMOSTRARSOCIOS` |
| Beneficiarios (`FrmBeneficiarios`) | `SPMOSTRARBENEFICIARIOS` |

- Todo el acceso a datos usa procedimientos almacenados con parámetros tipados (sin SQL concatenado).
- Errores de SQL Server traducidos a mensajes legibles (`MensajesError`).
- Conexión configurable por `App.config` o variables de entorno, con protección frente a `;` en contraseñas.

## 🏗️ Arquitectura

```mermaid
flowchart TD
    P["Program"] --> M["FrmBienvenida (menú)"]
    M --> F["Frm* (7 ventanas con grilla)"]
    F --> C["Cargador"]
    C --> A["CAcceso (SqlClient, procedimientos almacenados)"]
    A --> CC["ConexionConfig (App.config / variables de entorno)"]
    A --> DB[("SQL Server: BD_ROTARY")]
    C --> E["MensajesError"]
    T["SQL_ROTARY.Tests (xunit)"] -.-> CC
    T -.-> A
    T -.-> E
```

<details>
<summary>Estructura de carpetas</summary>

```
SQL_ROTARY/           Aplicación WinForms (.csproj clásico, .NET Framework 4.7.2)
SQL_ROTARY.Tests/     Pruebas xunit (net8.0) de la lógica sin interfaz
BD_ROTARY.bak         Copia de seguridad de la base (ver Seguridad)
SQL_ROTARY.sln
.github/workflows/ci.yml
```

</details>

## 🚀 Inicio rápido

| Requisito | Detalle |
|---|---|
| Windows | .NET Framework 4.7.2 y Visual Studio 2022 (o MSBuild) |
| SQL Server / Express | Con `BD_ROTARY` restaurada desde `BD_ROTARY.bak` |
| NuGet | `FontAwesome.Sharp 6.6.0` (se restaura solo) |

1. Restaura `BD_ROTARY.bak` en tu instancia de SQL Server (SSMS: *Restaurar base de datos*). La restauración se comprobó en SQL Server 2025.
2. Configura la conexión en `SQL_ROTARY/App.config` o con variables de entorno (tienen prioridad).
3. Abre `SQL_ROTARY.sln` en Visual Studio y ejecuta, o compila:

```bash
nuget restore SQL_ROTARY.sln
msbuild SQL_ROTARY.sln /p:Configuration=Release
```

<details>
<summary>Variables de conexión</summary>

| Clave | Por defecto | Notas |
|---|---|---|
| `ROTARY_SQL_SERVER` | `.\SQLEXPRESS` | Instancia de SQL Server |
| `ROTARY_SQL_DATABASE` | `BD_ROTARY` | |
| `ROTARY_SQL_USER` | *(vacío)* | Vacío = autenticación integrada de Windows |
| `ROTARY_SQL_PASSWORD` | *(vacío)* | Solo con usuario; no la escribas en un archivo versionado |

</details>

## 🧪 Pruebas

20 pruebas xunit (todas pasan al escribir este README) sobre la cadena de conexión (incluida la protección frente a `;`), el mapeo de parámetros de `CAcceso` y los mensajes de error.

```bash
dotnet test SQL_ROTARY.Tests/SQL_ROTARY.Tests.csproj
```

No hay pruebas de las ventanas ni de integración contra SQL Server. CI (`.github/workflows/ci.yml`) ejecuta las pruebas y compila la aplicación en `windows-latest`.

## 🔒 Seguridad

- **Advertencia:** `BD_ROTARY.bak` está versionado desde el historial original y puede contener datos personales. No publiques ni compartas el repositorio sin revisar ese archivo; retirarlo del historial es decisión del propietario.
- No hay credenciales en el código: la conexión se configura por `App.config` o variables de entorno; por defecto usa autenticación integrada de Windows.
- Sin inicio de sesión propio: el acceso depende de los permisos de SQL Server.

## 🚧 Lo que todavía no existe

- Alta, edición y baja de registros (los botones existen sin lógica).
- Autenticación de usuarios, roles y validación de formularios.
- Un componente base compartido: las siete ventanas repiten la misma estructura.
- Diseño de ventana adaptable e internacionalización (diseño fijo).
- Script de esquema con datos ficticios para reemplazar el `.bak`.

## 📄 Licencia

Sin licencia definida: todos los derechos reservados por defecto.

<div align="center"><sub>Hecho por Luiss2080 · C# · Windows Forms · SQL Server</sub></div>

---

# 🌐 ClubGest - Nueva Generación (Plataforma Web)

Este repositorio ahora incluye también la evolución del sistema hacia una plataforma web integral, diseñada bajo principios de Arquitectura Limpia (Hexagonal).

## 🚀 Stack Tecnológico (Web)
- **Backend (API RESTful):** Laravel 11, Sanctum (Seguridad JWT), Servicios Desacoplados.
- **Frontend (Web App):** Next.js (App Router), React 18, TailwindCSS v4, TypeScript.
- **Pagos y Fintech:** Integración nativa con Stripe Checkout y Webhooks.

## ⚙️ Módulos y Capacidades Añadidas
1. **Sistema Financiero de Bucle Cerrado (Stripe):** Cobros seguros (PCI Compliance), Webhooks automatizados y motor de reportes financieros exportables en CSV.
2. **Interfaz Ultra-Premium (UI/UX):** Efectos Glassmorphism, Dark Mode Nativo inteligente, Paleta de Comandos Global (Omnibar con `Ctrl+K`) y un Chatbot IA.
3. **Seguridad Avanzada:** RBAC (Roles) para Voluntarios y Administradores, y validación estricta (bloqueo de archivos maliciosos).

## 🛠️ Instalación (Entorno Web Local)
```bash
# 1. Levantar el Backend (Laravel)
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve

# 2. Levantar el Frontend (Next.js)
cd frontend
npm install
npm run dev
```
