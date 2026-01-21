# Panel de Sincronización de Productos - Tiendas MARS

## 📝 Descripción

Se ha agregado una nueva sección al panel de carga (`mars_upload_2025-main`) que permite sincronizar productos directamente desde Google Sheets a la base de datos mediante la API de Google Apps Script.

## ✨ Características Agregadas

### 1. Nueva Sección de Sincronización
- **Ubicación**: Entre la sección de carga de Excel y carga de imágenes
- **Función**: Sincronizar productos desde Google Sheets API
- **Interfacede usuario moderna** con:
  - Estadísticas en tiempo real
  - Barra de progreso animada
  - Notificaciones visuales
  - Iconos animados durante la sincronización

### 2. Estadísticas Mostradas
- **Estado**: Listo / Sincronizando / Exitoso / Error
- **Productos**: Contador de productos sincronizados
- **Última Sincronización**: Fecha y hora del último sync

### 3. Funcionalidad
- Botón **"Sincronizar Ahora"** que:
  1. Se conecta a la API de Google Apps Script
  2. Obtiene todos los productos
  3. Los guarda en la base de datos PostgreSQL
  4. Muestra el progreso en tiempo real
  5. Notifica el resultado (éxito o error)

## 📁 Archivos Modificados

### 1. `index.html`
```html
- Agregada nueva sección: "Sincronización desde Google Sheets"
- Elementos de UI: botón sync, estadísticas, barra de progreso
```

### 2. `styles.css`
```css
- Estilos para .sync-container
- Estilos para .sync-stats y .stat-item
- Estilos para .btn-sync con gradiente
- Animación de rotación para el ícono de sincronización
- Estilos para la barra de progreso .sync-progress
```

### 3. `main.js`
```javascript
- Función syncFromAPI() - Maneja la sincronización
- Función showGlobalNotification() - Muestra notificaciones
- Ambas funciones accesibles globalmente
```

## 🚀 Cómo Usar

### Desde la Interfaz Web

1. Abrir el archivo `index.html` en el navegador
2. Localizar la sección **"Sincronización desde Google Sheets"**
3. Hacer clic en el botón **"Sincronizar Ahora"**
4. Esperar a que complete (verás el progreso en tiempo real)
5. Verificar la notificación de éxito

### Configuración del Backend

La URL del backend está configurada en `main.js`:

```javascript
const API_URL = 'https://marsback2026-production.up.railway.app/data/upload';
```

**Importante**: Ajusta esta URL según tu configuración local.

## 🎨 Diseño

### Colores
- **Principal**: #4361ee (Azul)
- **Éxito**: #4cc9f0 (Cyan)
- **Error**: #f72585 (Rosa)
- **Gris**: #6c757d

### Tipografía
- **Fuente**: Roboto
- **Iconos**: Font Awesome 6.4.0

### Responsividad
- Diseño adaptativo que funciona en escritorio y móvil
- Grid CSS para las estadísticas
- Animaciones suaves y modernas

## 📊 Flujo de Sincronización

```
┌─────────────────────┐
│ Usuario hace clic   │
│ en "Sincronizar"    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Mostrar progreso    │
│ 30%: Conectando...  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Llamada POST a      │
│ /data/upload        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Backend:            │
│ 1. Llama a Google   │
│ 2. Obtiene 2144     │
│    productos        │
│ 3. Guarda en BD     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Actualizar UI       │
│ - Progreso: 100%    │
│ - Mostrar cantidad  │
│ - Hora de sync      │
│ - Notificación      │
└─────────────────────┘
```

## 🔧 Troubleshooting

### Error: "Error en la sincronización"
- **Causa**: Backend no disponible o URL incorrecta
- **Solución**: 
  1. Verificar que el backend esté corriendo en el puerto 4000
  2. Ajustar la URL en `main.js` si es necesario
  3. Verificar la consola del navegador para más detalles

### Error: "Cannot read property 'textContent'"
- **Causa**: Elementos del DOM no encontrados
- **Solución**: Asegurar que todos los IDs estén correctos en `index.html`

### La sincronización tarda mucho
- **Normal**: La API de Google puede tardar 5-10 segundos
- **Timeout**: Configurado en 30 segundos
- **Si falla**: Verificar conexión a internet y disponibilidad de la API

## 📝 Notas Técnicas

### Headers de la Petición
```javascript
{
    'Content-Type': 'application/json'
}
```

### Respuesta Esperada del Backend
```json
{
    "success": true,
    "message": "Productos sincronizados correctamente",
    "count": 2144
}
```

### En Caso de Error
```json
{
    "success": false,
    "error": "Mensaje de error"
}
```

## 🎯 Próximas Mejoras Sugeridas

1. **Sincronización Automática**: Programar sync cada hora
2. **Filtros**: Permitir sincronizar solo ciertos productos
3. **Historial**: Mostrar registro de sincronizaciones anteriores
4. **Notificaciones Push**: Alertar cuando haya nuevos productos
5. **Modo Offline**: Caché local de productos

## 📞 Soporte

Para problemas o preguntas:
- Revisar los logs del navegador (F12 → Console)
- Verificar los logs del backend
- Consultar la documentación de la API de Google Apps Script

---

**Versión**: 1.0.0  
**Fecha**: Enero 2026  
**Autor**: Tiendas MARS Development Team
