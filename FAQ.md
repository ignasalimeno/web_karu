# FAQ - Preguntas Frecuentes sobre tu Sitio Karú

## 🤔 Preguntas Generales

### P: ¿El sitio ya está listo para publicar?
**R:** Sí, 95%. Solo necesitas:
1. Actualizar tu teléfono y email en `contact.html`
2. Subir los archivos a Donweb
3. Verificar que se vea bien

### P: ¿Necesito conocer HTML/CSS?
**R:** No. Para cambios básicos no. Si quieres cambiar colores, sí necesitas editar CSS.

### P: ¿Cuánto va a costar subirlo?
**R:** Nada. Ya tienes hosting en Donweb. Solo necesitas acceso al panel.

### P: ¿Se va a eliminar mi dominio?
**R:** No. Mantienes el mismo dominio, solo cambias el contenido (WordPress → Sitio estático).

---

## 🌐 Preguntas sobre Donweb

### P: ¿Cómo accedo a Donweb?
**R:** 
1. Ve a [panel.donweb.com](https://panel.donweb.com)
2. Usuario: (tu usuario de Donweb)
3. Contraseña: (tu contraseña de Donweb)

### P: ¿Dónde está el "Administrador de Archivos"?
**R:** En el panel principal, busca:
- "Administrador de Archivos" o
- "File Manager" o
- "Gestor de Archivos"

Está en el menú principal.

### P: ¿Qué es public_html?
**R:** Es la carpeta raíz de tu sitio web. Todo lo que subas aquí es visible en internet en `tudominio.com`.

### P: ¿Debo eliminar TODO WordPress?
**R:** Sí, si deseas reemplazarlo completamente. Pero primero haz backup.

### P: ¿Cómo hago backup de WordPress?
**R:** En Donweb:
1. Administrador de Archivos
2. Click derecho en la carpeta `wp-content`
3. "Descargar" o "Comprimir"
4. Guarda en tu computadora

---

## 📤 Preguntas sobre Subir Archivos

### P: ¿FTP o File Manager, cuál es mejor?
**R:**
- **FTP**: Más rápido, especialmente para muchos archivos
- **File Manager Web**: Más fácil, sin programas extra

Recomendamos FTP si tienes muchos archivos.

### P: ¿Qué es FTP?
**R:** Es un protocolo para transferir archivos a un servidor por internet. Necesitas:
1. Cliente FTP (FileZilla - gratuito)
2. Credenciales FTP (usuario, contraseña, servidor)

### P: ¿Cómo obtengo credenciales FTP de Donweb?
**R:** En el panel:
1. Busca "FTP" o "Conexión FTP"
2. Debería mostrarte usuario, contraseña, servidor
3. Si no, contáctate con soporte

### P: ¿FileZilla es seguro?
**R:** Sí, es gratis y de código abierto. Descarga de [filezilla-project.org](https://filezilla-project.org).

### P: ¿Dónde descargo FileZilla?
**R:** [https://filezilla-project.org/download.php](https://filezilla-project.org/download.php)

Elige tu sistema operativo (Windows, Mac, Linux).

### P: ¿En qué orden subo los archivos?
**R:** No importa el orden, pero es organizado hacerlo así:
1. Carpeta `css/` (estilos)
2. Carpeta `js/` (scripts)
3. Carpeta `images/` (imágenes)
4. Archivos HTML (`index.html`, `contact.html`)

### P: ¿Cuánto pesa el sitio?
**R:** ~5-10 MB con imágenes. Rápido de subir incluso con conexión normal.

---

## 🎨 Preguntas sobre Diseño y Contenido

### P: ¿Puedo cambiar los colores?
**R:** Sí. Están en `css/style.css`. Busca:
- `#00c2a5` (turquesa claro)
- `#00a388` (turquesa oscuro)
- `#2957f1` (azul)

Reemplaza con tus colores.

### P: ¿Puedo cambiar el texto?
**R:** Sí. Abre `index.html` o `contact.html` con un editor de texto y edita.

Busca texto que reconozcas y cámbialo.

### P: ¿Las imágenes placeholder se ven mal?
**R:** Sí, son de ejemplo. Reemplázalas en `images/img-1.png`, `img-2.png`, etc.

### P: ¿Cómo cambio las imágenes?
**R:** 
1. Prepara tus imágenes (jpg, png)
2. Guárdalas con los mismos nombres
3. Sube a la carpeta `images/`

### P: ¿Puedo agregar más páginas?
**R:** Sí. Copia `contact.html`, cámbialo, y agrega enlace en el menú.

### P: ¿El sitio es responsive (mobile-friendly)?
**R:** Sí, totalmente. Funciona en móviles, tablets y desktop.

---

## 🔧 Preguntas Técnicas

### P: ¿Qué es HTML, CSS, JavaScript?
**R:**
- **HTML**: Estructura (contenido)
- **CSS**: Estilos (colores, diseño)
- **JavaScript**: Interactividad (efectos, carruseles)

El sitio incluye todo.

### P: ¿Necesito instalar algo?
**R:** No. Es un sitio estático. No necesita instalación.

### P: ¿Funciona en todos los navegadores?
**R:** Sí, en Chrome, Firefox, Safari, Edge.

### P: ¿Por qué eliminar WordPress?
**R:** Porque:
- Ocupa más espacio
- Es más lento
- Usa más recursos del servidor
- Para un sitio corporativo simple, un HTML estático es mejor

### P: ¿Puedo recuperar el WordPress después?
**R:** Sí, si hiciste backup. Restaura desde el panel.

### P: ¿El sitio tiene base de datos?
**R:** No. Es un sitio estático (sin base de datos).

El formulario de contacto será solo visual hasta que lo conectes con un backend.

---

## 📧 Preguntas sobre Contacto/Formulario

### P: ¿El formulario funciona?
**R:** Visualmente sí, pero no envía emails. Necesita backend.

### P: ¿Cómo hago funcional el formulario?
**R:** Opciones:
1. **Formspree** (fácil): Conecta formulario con emails
2. **EmailJS** (fácil): JavaScript + tu email
3. **Backend PHP** (complejo): Servidor + código

### P: ¿Debo actualizar el email ahora?
**R:** Sí, en `contact.html` cambia:
```html
info@karu.com.ar  →  tu-email@tudominio.com
```

---

## 🚀 Preguntas sobre Deploy

### P: ¿Cuánto tarda en verse en internet?
**R:** 
- Inmediato con File Manager web
- 1-2 minutos con FTP
- Hasta 24 horas para DNS (raramente)

### P: ¿Mi dominio sigue funcionando?
**R:** Sí, simplemente verás el nuevo sitio en lugar de WordPress.

### P: ¿Se afecta mi email?
**R:** No. El email sigue funcionando igual.

### P: ¿Qué hago si algo sale mal?
**R:** 
1. Restaura el backup
2. Intenta de nuevo
3. Contacta soporte Donweb

---

## 📱 Preguntas sobre Mobile

### P: ¿Se ve bien en celular?
**R:** Sí, es responsive.

### P: ¿Se ve igual que en desktop?
**R:** No, se adapta automáticamente. Menú colapsable, imágenes se redimensionan.

### P: ¿Probaste en mobile?
**R:** El template es profesional y responsive. Debería verse bien.

---

## ⏰ Preguntas sobre Tiempo

### P: ¿Cuánto tarda todo el proceso?
**R:**
- Actualizar datos: 5 min
- Subir archivos: 15 min
- Total: ~20-30 minutos

### P: ¿Cuándo puedo hacerlo?
**R:** Cuando quieras. Recuerda hacer backup de WordPress primero.

### P: ¿Se puede hacer de noche?
**R:** Sí, el sitio estará disponible inmediatamente después de subir.

---

## 🆘 Problemas Comunes

### Problema: "No puedo conectarme a FTP"
**Soluciones:**
1. Verifica usuario/contraseña
2. Verifica el servidor (host)
3. Verifica puerto (generalmente 21)
4. Contacta soporte Donweb

### Problema: "El sitio se ve feo"
**Soluciones:**
1. Espera 5 minutos (caché del navegador)
2. Recarga con Ctrl+Shift+R (borrar caché)
3. Verifica en navegador privado
4. Verifica que subiste todas las carpetas

### Problema: "Las imágenes no cargan"
**Soluciones:**
1. Verifica que subiste la carpeta `images/`
2. Verifica ruta en HTML
3. Verifica que los archivos tienen los nombres correctos

### Problema: "El menú no funciona"
**Soluciones:**
1. Verifica JavaScript esté subido en `js/`
2. Verifica los links en HTML
3. Recarga la página

### Problema: "El formulario no funciona"
**Soluciones:**
- Es normal. Necesita backend.
- Por ahora es solo visual.
- Implementa Formspree o EmailJS después.

---

## 💡 Tips Útiles

### Tip 1: Editor de Texto
Para editar HTML/CSS, usa:
- **VSCode** (gratuito) - Recomendado
- **Sublime Text**
- **Notepad++** (Windows)
- Bloc de notas (menos recomendado)

### Tip 2: Vista Previa
Antes de subir, abre `index.html` en tu navegador:
1. Haz clic derecho → Abrir con → Navegador
2. Verifica que se vea bien

### Tip 3: Backup
Siempre haz backup antes de cambios:
1. Descarga la carpeta actual desde Donweb
2. Guárdala con fecha: `backup_2026-01-14/`

### Tip 4: Cambios Pequeños
Si haces cambios después:
1. Edita archivos locales
2. Sube solo los archivos que cambiaste
3. No necesitas subir todo de nuevo

---

## 📞 Contacto y Soporte

### Soporte Donweb
- **Chat**: panel.donweb.com (botón chat)
- **Email**: soporte@donweb.com
- **Teléfono**: Consulta en tu contrato

### Si necesitas ayuda técnica
- Revisa los documentos incluidos
- Busca el problema en Google
- Contacta al desarrollador del sitio

---

## ✅ Checklist Antes de Publicar

- [ ] Actualicé teléfono y email en `contact.html`
- [ ] Hice backup de WordPress
- [ ] Tengo credenciales de Donweb
- [ ] Descargué FileZilla (o usaré File Manager web)
- [ ] Verifiqué que los archivos están completos
- [ ] Probé `index.html` en navegador local
- [ ] Estoy listo para subir

---

**¿Aún con dudas? Revisa los otros documentos:**
- `GUIA_RAPIDA.md` - Pasos rápidos
- `INSTRUCCIONES_DONWEB.md` - Detalle paso a paso
- `CAMBIOS_REALIZADOS.md` - Qué se modificó

---

**¡Adelante! 🚀**
