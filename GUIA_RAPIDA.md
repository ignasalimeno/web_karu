# 🚀 Guía Rápida - Tu Sitio Karú está Listo

## ✨ ¿Qué se hizo?

Adaptamos un template web profesional para convertirlo en tu **sitio corporativo de Karú**:

```
❌ Template Genérico (HomeCare)  →  ✅ Sitio Karú Profesional
```

### Transformaciones Realizadas:

| Aspecto | Cambio |
|--------|--------|
| 🎨 **Colores** | Paleta Karú (turquesa #00c2a5, azul #2957f1) |
| 📝 **Contenido** | Salesforce, integraciones, IA, servicios tech |
| 🏢 **Logo** | Tu logo_web_color.svg + isotipo |
| 🌐 **Idioma** | Español |
| 📱 **Responsive** | Adapta a móviles, tablets, desktop |
| 🔗 **Navegación** | Menú profesional + secciones internas |
| 📄 **Páginas** | Inicio + Contacto |

---

## 📊 Estructura del Sitio

```
PÁGINA DE INICIO (index.html)
│
├─ CARRUSEL (3 imágenes)
│  ├─ "Soluciones Tecnológicas" (turquesa)
│  ├─ "Integraciones Inteligentes" (azul)
│  └─ "Cercanía Empresarial"
│
├─ SOLUCIONES
│  └─ Texto + imágenes sobre servicios
│
├─ SOBRE NOSOTROS
│  └─ Quiénes somos + video
│
├─ POR QUÉ ELEGIRNOS
│  ├─ Expertos Salesforce
│  ├─ Integraciones Inteligentes
│  └─ Optimización con IA
│
├─ NUESTROS SERVICIOS
│  ├─ Implementación Salesforce
│  ├─ Integraciones de Sistemas
│  ├─ Optimización con IA
│  └─ Formulario de contacto
│
├─ TESTIMONIOS (carrusel)
│  └─ 3 testimonios sobre implementaciones
│
└─ FOOTER
   ├─ Contacto (teléfono, email, ubicación)
   ├─ Enlaces útiles
   └─ Redes sociales

PÁGINA DE CONTACTO (contact.html)
└─ Formulario + información de servicios
```

---

## 🎯 Pasos para Publicar

### **PASO 1: Actualizar Datos Locales** (5 min)

Abre `html/contact.html` y reemplaza:

```html
Teléfono: +54 (11) XXXX-XXXX   → Tu teléfono real
Email: info@karu.com.ar        → Tu email real
Ubicación: Buenos Aires, Argentina → Tu ubicación
```

### **PASO 2: Acceder a Donweb** (2 min)

1. Ve a [panel.donweb.com](https://panel.donweb.com)
2. Inicia sesión
3. Busca tu dominio en la lista

### **PASO 3: Eliminar WordPress** (5 min)

1. Abre "Administrador de Archivos" o "File Manager"
2. Navega a **public_html**
3. Selecciona TODO y elimina (o respaldalo)

⚠️ **CONSEJO**: Haz backup antes

### **PASO 4: Subir Archivos** (10-15 min)

#### Opción A: FTP (Recomendado)
1. Descarga **FileZilla** (gratuito)
2. Conectate con credenciales FTP de Donweb
3. Navega a **public_html**
4. Copia TODO desde la carpeta `html/` de tu proyecto

#### Opción B: File Manager Web
1. En Donweb, usa "Subir Archivos"
2. Sube carpetas: `css/`, `js/`, `images/`
3. Sube archivos: `index.html`, `contact.html`

### **PASO 5: Verificar** (2 min)

1. Abre tu navegador
2. Entra a `https://tudominio.com`
3. ¡Deberías ver tu sitio Karú!

---

## 📁 Carpetas Principales

```
html/                    ← TODO ESTO VA A public_html
├── index.html          ← Página principal (IMPORTANTE)
├── contact.html        ← Página de contacto
├── css/                ← Estilos (actualizado con tus colores)
│   ├── style.css       (✅ Listo)
│   └── bootstrap.min.css
├── js/                 ← Scripts
│   ├── jquery.min.js
│   └── bootstrap.bundle.min.js
└── images/             ← Imágenes (tus logos incluidos)
    ├── logo_web_color.svg    ← Tu logo
    ├── isotipo.svg           ← Tu isotipo
    └── ... más imágenes
```

---

## 🎨 Colores Utilizados

**Paleta Corporativa Karú:**

| Color | Código | Uso |
|-------|--------|-----|
| 🟢 Turquesa Claro | #00c2a5 | Botones principales, títulos |
| 🟢 Turquesa Oscuro | #00a388 | Botones secundarios |
| 🔵 Azul | #2957f1 | Acentos, highlights |
| 🔵 Azul Oscuro | #0c277c | Detalles |

---

## 🛠️ Personalizaciones Adicionales (Opcional)

### Si quieres mejorar el sitio:

1. **Cambiar imágenes placeholder**
   - Reemplaza `images/img-1.png`, `img-2.png`, etc.
   - Con tus propias fotos/diseños

2. **Agregar más servicios**
   - Duplica la sección de "Nuestros Servicios"
   - Personaliza títulos e iconos

3. **Hacer funcional el formulario**
   - Actualmente es estático (solo visual)
   - Necesita backend (PHP, Node.js) o servicio (Formspree, EmailJS)

4. **Agregar más páginas**
   - Copia `contact.html`
   - Modifica contenido y enlaces

---

## 📞 Soporte y Ayuda

### Si necesitas:

| Problema | Solución |
|----------|----------|
| No sé cómo usar FTP | Lee "INSTRUCCIONES_DONWEB.md" |
| Se ve feo en móvil | Ya es responsive, verifica después de subir |
| Formulario no funciona | Necesita backend (próximo paso) |
| Quiero cambiar colores | Edita `css/style.css` |
| Quiero agregar secciones | Edita `index.html` |

---

## ⏱️ Timeline Recomendado

```
HOY:
☑ Revisar y personalizar datos locales
☑ Subir a Donweb (30 min máximo)
☑ Verificar que vea bien

ESTA SEMANA:
☑ Agregar imágenes propias
☑ Cambiar textos si lo deseas

PRÓXIMAS SEMANAS:
☑ Hacer funcional el formulario
☑ Agregar analytics
☑ Optimizar para SEO
☑ Crear blog (opcional)
```

---

## 🎉 ¡Listo!

Tu sitio Karú está completamente personalizado y listo para la web.

**Próximo paso**: Sigue los pasos 1-5 de "Pasos para Publicar" arriba.

---

**Documentos incluidos:**
- ✅ `README.md` - Resumen general
- ✅ `CAMBIOS_REALIZADOS.md` - Detalle técnico de cambios
- ✅ `INSTRUCCIONES_DONWEB.md` - Guía paso a paso para Donweb
- ✅ `GUIA_RAPIDA.md` - Este archivo

**¡Éxito! 🚀**
