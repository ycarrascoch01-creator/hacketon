# 🌤️ Aplicación de Clima Avanzada

Una aplicación web moderna y responsive para pronósticos del clima con mapas interactivos, radar meteorológico y reportes detallados.

## 🚀 Características

- **Búsqueda de ciudades** con API de OpenWeatherMap
- **Mapas interactivos** con Leaflet.js
- **Radar meteorológico** didáctico con animaciones
- **Reportes meteorológicos** con fórmulas científicas
- **Diseño responsive** para móvil y escritorio
- **Tema oscuro** moderno con efectos glassmorphism
- **Calendario en tiempo real**

## ⚙️ Configuración

### 1. Obtener API Key de OpenWeatherMap

1. Ve a [OpenWeatherMap](https://openweathermap.org/api)
2. Crea una cuenta gratuita
3. Obtén tu API key

### 2. Configurar la API Key

1. Abre el archivo `script.js`
2. Busca la línea:
   ```javascript
   const API_KEY = 'TU_API_KEY'; // Replace with your actual API key
   ```
3. Reemplaza `'TU_API_KEY'` con tu API key real:
   ```javascript
   const API_KEY = 'tu_api_key_aqui';
   ```

### 3. Ejecutar la aplicación

1. Abre el archivo `index.html` en tu navegador web
2. ¡Disfruta de la aplicación!

## 📱 Funcionalidades

### Búsqueda de Ciudades
- Escribe el nombre de una ciudad en la barra de búsqueda
- Selecciona de las sugerencias automáticas
- Los datos se obtienen de la API real de OpenWeatherMap

### Mapas Interactivos
- Haz clic en cualquier punto del mapa para obtener datos del clima
- Cambia entre diferentes capas (satélite, calle, oscuro)
- Usa el botón de ubicación para encontrar tu posición actual

### Radar Meteorológico
- Visualiza la precipitación en tiempo real
- Controles de reproducción, pausa y actualización
- Leyenda educativa con intensidades de precipitación

### Reportes Meteorológicos
- Genera reportes detallados con datos reales
- Fórmulas meteorológicas científicas
- Alertas automáticas de clima severo
- Predicciones a largo plazo

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica
- **CSS3** - Estilos modernos con Grid y Flexbox
- **JavaScript ES6+** - Funcionalidad interactiva
- **Leaflet.js** - Mapas interactivos
- **Font Awesome** - Iconos
- **OpenWeatherMap API** - Datos meteorológicos reales

## 📋 Estructura del Proyecto

```
hacketon/
├── index.html          # Estructura principal
├── styles.css          # Estilos CSS
├── script.js           # Lógica JavaScript
└── README.md           # Este archivo
```

## 🔧 Personalización

### Cambiar Colores del Tema
Modifica las variables CSS en `styles.css`:
```css
:root {
    --primary-color: #4caf50;
    --secondary-color: #2196f3;
    --accent-color: #ffeb3b;
}
```

### Agregar Nuevas Ciudades
Edita el array `cities` en la función `getCitySuggestions()` en `script.js`.

### Modificar Fórmulas Meteorológicas
Las fórmulas están en las funciones que empiezan con `calculate` en `script.js`.

## 🐛 Solución de Problemas

### La búsqueda no funciona
- Verifica que hayas configurado correctamente la API key
- Asegúrate de que la API key sea válida y activa
- Revisa la consola del navegador para errores

### Los mapas no se cargan
- Verifica tu conexión a internet
- Asegúrate de que Leaflet.js se esté cargando correctamente

### El reporte no se genera
- Verifica que hayas ingresado una ubicación válida
- Asegúrate de que la API key esté configurada

## 📞 Soporte

Si encuentras algún problema o tienes preguntas, revisa:
1. La consola del navegador para errores
2. La configuración de la API key
3. La conexión a internet

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

¡Disfruta usando la aplicación de clima! 🌤️
