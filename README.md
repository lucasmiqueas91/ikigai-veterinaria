# 🐾 Ikigai Clínica Veterinaria — App de Satisfacción del Cliente

App web progresiva (PWA) para medir la satisfacción de los clientes en el mostrador de atención. Funciona como archivo HTML único, sin servidor, sin base de datos externa, sin conexión a internet.

---

## ✨ Funcionalidades

### Vista Cliente
- Tres caritas animadas: 😊 Excelente · 😐 Regular · 😞 Mala
- Chips de motivos para votos negativos y regulares
- Campos opcionales: nombre, apellido y comentario
- Pantalla de agradecimiento con cuenta regresiva automática
- Regresa sola a la pantalla de votación

### Panel Administrador
- Login con usuario y contraseña
- Filtro por rango de fechas y rango horario
- **Por defecto muestra el día actual** (00:00 → hora actual)
- Filtro rápido haciendo clic en las tarjetas de estadísticas
- Gráfico de torta interactivo con votos y porcentajes
- Tabla de registros con modal de detalle completo
- Exportación a CSV

---

## 🚀 Cómo usar

### Opción 1 — Abrir directo (sin servidor)
Descargá `index.html` y abrilo con cualquier navegador moderno.

### Opción 2 — GitHub Pages (recomendado)
1. Hacé fork de este repositorio
2. Andá a **Settings → Pages**
3. En "Source" elegí la rama `main` y la carpeta `/ (root)`
4. GitHub te dará una URL pública, por ejemplo:
   ```
   https://tuusuario.github.io/ikigai-veterinaria/
   ```
5. Abrí esa URL en cualquier dispositivo

---

## 📱 Instalación como app (sin App Store ni Play Store)

### iPhone / iPad (Safari)
1. Abrí la URL de GitHub Pages en **Safari**
2. Tocá el botón de compartir ↑
3. Tocá **"Agregar a pantalla de inicio"**
4. Listo — funciona como app nativa

### Android (Chrome)
1. Abrí la URL en **Chrome**
2. Tocá los tres puntos ⋮ → **"Agregar a pantalla de inicio"**
3. Listo

---

## 🔐 Credenciales por defecto

| Campo    | Valor        |
|----------|-------------|
| Usuario  | `admin`     |
| Contraseña | `ikigai2025` |

> Para cambiar las credenciales, editá la línea en `index.html`:
> ```js
> const ADMIN_CREDS = { user: 'admin', pass: 'ikigai2025' };
> ```

---

## 💾 Almacenamiento de datos

Los datos se guardan en **localStorage** del navegador del dispositivo. Esto significa:

- ✅ No necesita internet ni servidor
- ✅ Los datos persisten entre sesiones
- ⚠️ Los datos son locales al dispositivo y navegador
- ⚠️ En Safari (iOS) los datos se limpian si no se usa la app por más de 7 días
- 💡 **Recomendación**: exportar CSV regularmente como respaldo

---

## 📁 Estructura del proyecto

```
ikigai-veterinaria/
├── index.html          # App completa (HTML + CSS + JS en un solo archivo)
├── README.md           # Esta documentación
├── CHANGELOG.md        # Historial de cambios
└── .github/
    └── ISSUE_TEMPLATE.md
```

---

## 🛠️ Tecnologías

- HTML5 / CSS3 / JavaScript (vanilla) — sin frameworks
- [Chart.js 4.4](https://www.chartjs.org/) — gráfico de torta
- Google Fonts — Playfair Display + DM Sans
- localStorage API — persistencia de datos

---

## 📋 Exportación de datos

Desde el panel de administrador podés exportar todos los registros (o los filtrados) a un archivo `.csv` compatible con Excel y Google Sheets.

Columnas exportadas: `Fecha, Hora, Calificación, Nombre, Apellido, Comentario, Motivos`

---

## 📄 Licencia

Uso interno — Ikigai Clínica Veterinaria. Todos los derechos reservados.
