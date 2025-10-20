# Comcell - Landing Page

Landing page profesional para Comcell, distribuidor autorizado de Telcel.

## 🚀 Características

- **Diseño Responsivo**: Optimizado para todos los dispositivos (móvil, tablet, desktop)
- **Navegación Suave**: Menú con scroll suave y navegación intuitiva
- **Secciones Principales**:
  - Hero con llamado a la acción
  - Servicios ofrecidos
  - Planes Telcel
  - Equipos destacados
  - Formulario de contacto
- **Animaciones**: Efectos visuales modernos al hacer scroll
- **Colores Telcel**: Diseño con la paleta de colores oficial

## 🎨 Tecnologías

- HTML5
- CSS3 (con variables CSS y Flexbox/Grid)
- JavaScript vanilla
- Google Fonts (Poppins)

## 📦 Estructura del Proyecto

```
comcell-landing/
├── index.html      # Estructura principal
├── styles.css      # Estilos y diseño
├── script.js       # Interactividad
└── README.md       # Documentación
```

## 🚀 Cómo usar

1. Clona el repositorio:
```bash
git clone https://github.com/migue19/comcell-landing.git
cd comcell-landing
```

2. Abre `index.html` en tu navegador o usa un servidor local:
```bash
# Opción 1: Python
python3 -m http.server 8000

# Opción 2: Node.js (con http-server)
npx http-server

# Opción 3: PHP
php -S localhost:8000
```

3. Visita `http://localhost:8000` en tu navegador

## 📝 Personalización

### Colores
Los colores están definidos como variables CSS en `styles.css`:
```css
--primary-color: #0051A3;
--secondary-color: #00A3E0;
--accent-color: #FFB81C;
```

### Contenido
- **Planes**: Edita los precios y características en la sección `#planes` de `index.html`
- **Servicios**: Modifica los iconos y descripciones en la sección `#servicios`
- **Contacto**: Actualiza dirección, teléfono y email en la sección `#contacto`

### Formulario
El formulario actualmente muestra un mensaje de éxito. Para conectarlo a un backend:
1. Edita la función `submit` en `script.js`
2. Agrega tu endpoint API
3. Implementa validación adicional según necesites

## 📱 Responsive

La página está optimizada para:
- 📱 Móviles (< 480px)
- 📱 Tablets (480px - 768px)
- 💻 Desktop (> 768px)

## 🎯 Próximas Mejoras

- [ ] Integrar backend para formulario de contacto
- [ ] Agregar galería de imágenes de equipos reales
- [ ] Implementar sistema de carrito de compras
- [ ] Añadir chat en vivo
- [ ] Integrar API de Telcel para planes actualizados
- [ ] Agregar modo oscuro

## 📄 Licencia

Este proyecto es privado y pertenece a Comcell.

## 👨‍💻 Autor

Desarrollado con ❤️ para Comcell - Distribuidor Autorizado Telcel

