# 🔗 Configuración de Redes Sociales

Este archivo te muestra cómo configurar los enlaces reales de tus redes sociales en el portafolio.

## 📱 Redes Sociales Configuradas

### 1. **Facebook**
```html
<a href="https://facebook.com/tu.usuario" class="social-icon" target="_blank">
    <i class="fab fa-facebook-f"></i>
</a>
```
- **URL**: `https://facebook.com/tu.usuario`
- **Icono**: `fa-facebook-f`
- **Color hover**: Azul Facebook (#1877f2)

### 2. **Instagram**
```html
<a href="https://instagram.com/tu.usuario" class="social-icon" target="_blank">
    <i class="fab fa-instagram"></i>
</a>
```
- **URL**: `https://instagram.com/tu.usuario`
- **Icono**: `fa-instagram`
- **Color hover**: Gradiente Instagram

### 3. **GitHub**
```html
<a href="https://github.com/tu.usuario" class="social-icon" target="_blank">
    <i class="fab fa-github"></i>
</a>
```
- **URL**: `https://github.com/tu.usuario`
- **Icono**: `fa-github`
- **Color hover**: Gris oscuro (#333)

### 4. **WhatsApp**
```html
<a href="https://wa.me/1234567890" class="social-icon" target="_blank">
    <i class="fab fa-whatsapp"></i>
</a>
```
- **URL**: `https://wa.me/1234567890` (reemplaza con tu número)
- **Icono**: `fa-whatsapp`
- **Color hover**: Verde WhatsApp (#25d366)

## 🚀 Cómo Configurar

### Paso 1: Editar index.html
Busca las secciones de redes sociales y reemplaza los enlaces `#` con tus URLs reales:

```html
<!-- En la sección Hero -->
<div class="social-icons">
    <a href="https://facebook.com/tu.usuario" class="social-icon" target="_blank">
        <i class="fab fa-facebook-f"></i>
    </a>
    <a href="https://instagram.com/tu.usuario" class="social-icon" target="_blank">
        <i class="fab fa-instagram"></i>
    </a>
    <a href="https://github.com/tu.usuario" class="social-icon" target="_blank">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://wa.me/1234567890" class="social-icon" target="_blank">
        <i class="fab fa-whatsapp"></i>
    </a>
</div>

<!-- En el Footer -->
<div class="footer-social">
    <a href="https://facebook.com/tu.usuario" target="_blank">
        <i class="fab fa-facebook-f"></i>
    </a>
    <a href="https://instagram.com/tu.usuario" target="_blank">
        <i class="fab fa-instagram"></i>
    </a>
    <a href="https://github.com/tu.usuario" target="_blank">
        <i class="fab fa-github"></i>
    </a>
    <a href="https://wa.me/1234567890" target="_blank">
        <i class="fab fa-whatsapp"></i>
    </a>
</div>
```

### Paso 2: Personalizar URLs
Reemplaza las siguientes URLs con tus perfiles reales:

- **Facebook**: `https://facebook.com/tu.usuario`
- **Instagram**: `https://instagram.com/tu.usuario`
- **GitHub**: `https://github.com/tu.usuario`
- **WhatsApp**: `https://wa.me/1234567890` (número sin + ni espacios)

### Paso 3: Agregar target="_blank"
El atributo `target="_blank"` abre los enlaces en una nueva pestaña, lo cual es recomendado para enlaces externos.

## 🎨 Personalización de Colores

Si quieres cambiar los colores de hover, puedes modificar el archivo `styles.css`:

```css
/* Colores personalizados para redes sociales */
.social-icon .fa-whatsapp:hover {
    background-color: #tu-color-whatsapp;
    border-color: #tu-color-whatsapp;
}

.social-icon .fa-facebook-f:hover {
    background-color: #tu-color-facebook;
    border-color: #tu-color-facebook;
}

.social-icon .fa-instagram:hover {
    background: tu-gradiente-personalizado;
    border-color: #tu-color-instagram;
}

.social-icon .fa-github:hover {
    background-color: #tu-color-github;
    border-color: #tu-color-github;
}
```

## 📱 Formato de Números de WhatsApp

Para WhatsApp, usa el formato internacional sin + ni espacios:

- **Ejemplo**: Si tu número es `+1 (555) 123-4567`
- **Formato**: `https://wa.me/15551234567`

## 🔒 Privacidad y Seguridad

- **WhatsApp**: Considera usar un número de trabajo o profesional
- **Redes Sociales**: Asegúrate de que tus perfiles sean públicos o apropiados para networking
- **GitHub**: Mantén tu repositorio actualizado y profesional

## ✨ Consejos Adicionales

1. **Consistencia**: Usa el mismo nombre de usuario en todas las redes si es posible
2. **Profesionalismo**: Mantén tus perfiles actualizados y apropiados para el trabajo
3. **Respuesta**: Responde mensajes de WhatsApp y comentarios en redes sociales
4. **Contenido**: Comparte contenido relevante en tus redes sociales

---

**¡Con estos cambios, tu portafolio tendrá enlaces funcionales a todas tus redes sociales!** 🎉
