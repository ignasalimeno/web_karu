# Instrucciones para Subir el Sitio Karú a Donweb

## Preparación del Sitio

El sitio ya está personalizado para **Karú** con:
- ✅ Logo y colores corporativos (turquesa #00c2a5, azul #2957f1)
- ✅ Contenido sobre soluciones Salesforce
- ✅ Secciones: Inicio, Soluciones, Sobre Nosotros, Ventajas, Contacto
- ✅ Responsive (funciona en móviles y desktop)

## Archivos Incluidos

```
new_site/html/
├── index.html                    # Página de inicio (principal)
├── contact.html                  # Página de contacto
├── css/
│   ├── style.css                # Estilos personalizados con tu paleta
│   ├── bootstrap.min.css
│   └── otros archivos CSS
├── js/
│   ├── jquery.min.js
│   ├── bootstrap.bundle.min.js
│   └── otros archivos JS
└── images/
    ├── logo_web_color.svg        # Tu logo en colores
    ├── isotipo.svg               # Tu isotipo
    └── otras imágenes
```

## Pasos para Subir a Donweb

### 1. Acceder al Panel de Control de Donweb

1. Entra a [panel.donweb.com](https://panel.donweb.com)
2. Usa tus credenciales (usuario y contraseña)
3. Busca tu dominio/hosting en la lista

### 2. Acceder al Administrador de Archivos (File Manager)

1. En el panel, busca **"Administrador de Archivos"** o **"File Manager"**
2. Se abrirá una interfaz para gestionar archivos
3. Navega a la carpeta **public_html** o **www** (esta es la raíz del sitio web)

### 3. Limpiar la Instalación Anterior (WordPress)

> ⚠️ **IMPORTANTE**: Haz un backup del WordPress actual antes de proceder

1. En public_html, verás los archivos de WordPress (wp-config.php, wp-content, etc.)
2. Selecciona todos los archivos y carpetas
3. Elimina todo (o muévelo a una carpeta de respaldo si Donweb lo permite)

### 4. Subir los Archivos del Nuevo Sitio

Tienes dos opciones:

#### **Opción A: Subir mediante FTP (Recomendado para velocidad)**

1. En el panel Donweb, busca **FTP** o **Conexión FTP**
2. Obtén tus credenciales (usuario FTP, contraseña, servidor)
3. Usa un cliente FTP como:
   - **FileZilla** (gratuito) - Descarga de [filezilla-project.org](https://filezilla-project.org)
   - **WinSCP** (para Windows)
   - **Cyberduck** (para Mac)

4. Conectate con:
   - **Host/Servidor**: El proporcionado por Donweb
   - **Usuario**: Tu usuario FTP
   - **Contraseña**: Tu contraseña FTP

5. Navega a **public_html**
6. Copia TODOS los archivos de la carpeta `html/` del sitio Karú a **public_html**

#### **Opción B: Subir mediante el File Manager web**

1. En public_html, busca un botón de **"Subir Archivos"** o **"Upload"**
2. Selecciona los archivos HTML, CSS, JS e imágenes
3. Carga los archivos en carpetas correspondientes:
   - HTML al raíz (index.html, contact.html)
   - Carpeta `css/` con los estilos
   - Carpeta `js/` con los scripts
   - Carpeta `images/` con las imágenes

### 5. Verificar el Sitio

1. Abre tu navegador y ve a tu dominio: `https://tudominio.com`
2. Deberías ver la página de inicio de Karú

## Próximos Pasos Recomendados

### A Corto Plazo:

1. **Actualizaciones de Contacto**
   - Abre `contact.html`
   - Reemplaza los placeholders:
     - `+54 (11) XXXX-XXXX` → Tu teléfono real
     - `info@karu.com.ar` → Tu email real
     - `Buenos Aires, Argentina` → Tu ubicación real

2. **Actualizar Redes Sociales** (footer)
   - Cambia los links de Facebook, Twitter, LinkedIn, Instagram
   - Los iconos están en la carpeta `images/`

3. **Agregar más información**
   - Personaliza el contenido de las secciones con tu información específica
   - Cambia las imágenes placeholder por tus propias fotos

### A Mediano Plazo:

1. **Formulario de Contacto Funcional**
   - El formulario actual es estático
   - Para hacerlo funcional, necesitarás:
     - Un backend (PHP, Node.js, etc.)
     - O un servicio como Formspree, EmailJS

2. **SSL/HTTPS**
   - Donweb suele incluir SSL gratis
   - Actívalo en el panel (busca "SSL" o "Certificado")

3. **SEO**
   - Optimiza títulos, descripciones meta
   - Agrega Google Analytics

4. **Página de Blog** (opcional)
   - Para contenido sobre Salesforce, IA, integraciones

## Archivos Editables Importantes

| Archivo | Qué cambiar |
|---------|-----------|
| `index.html` | Títulos, descripciones, textos principales |
| `contact.html` | Datos de contacto, formulario |
| `css/style.css` | Colores (ya están actualizados) |
| `images/` | Reemplazar con tus propias imágenes |

## Soporte Donweb

Si tienes problemas durante la carga:
- Chat en vivo: panel.donweb.com (botón de chat)
- Email: soporte@donweb.com
- Teléfono: +54 (011) XXXX-XXXX

## Estructura de Directorios Esperada

```
public_html/
├── index.html
├── contact.html
├── css/
│   ├── style.css
│   ├── bootstrap.min.css
│   └── ... (otros CSS)
├── js/
│   ├── jquery.min.js
│   ├── bootstrap.bundle.min.js
│   └── ... (otros JS)
└── images/
    ├── logo_web_color.svg
    ├── isotipo.svg
    └── ... (otras imágenes)
```

---

**¡Listo!** Tu sitio de Karú debería estar en línea. 

¿Necesitas ayuda con algo específico? Contáctame para soporte adicional.
