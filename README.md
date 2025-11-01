# Amores Ligados - Versión Moderna

Versión **moderna y mejorada** del sitio web **amoresligados.com** manteniendo el contenido original pero con diseño contemporáneo sofisticado.

## ✨ Características del Diseño Moderno

Esta versión mantiene el **contenido y estructura original** pero con mejoras sustanciales en UX/UI:

### 🎨 Paleta de Colores Moderna
- **Fondo:** Negro profundo (#0a0a0f) con gradientes animados
- **Texto:** Jerarquía tipográfica clara
- **Acentos:** Rosa (#ff6b9d), Púrpura (#c084fc), Crimson (#dc2626)
- **Efectos:** Gradientes suaves y transiciones fluidas

### 🖋️ Tipografía Premium
- **Títulos:** Playfair Display (serif elegante)
- **Cuerpo:** Inter (sans-serif moderna)
- **Jerarquía clara** y legibilidad optimizada

### 🎭 Efectos Visuales Modernos
- **Glassmorphism:** Tarjetas con efecto de vidrio esmerilado
- **Gradientes animados:** Fondos con orbes flotantes
- **Hover effects:** Interacciones suaves y profesionales
- **Shadows & Glow:** Sombras profundas con resplandor sutil

### 🚀 Mejoras UX/UI
- **Navegación fluida** con scroll suave
- **CTAs destacados** con gradientes llamativos
- **Responsive design** optimizado para móviles
- **Animaciones sutiles** que no distraen
- **Accesibilidad mejorada**

## 📦 Contenido

- **18 imágenes originales** del Wayback Machine
- **Mismo contenido** que la versión original
- **Estructura optimizada** para conversión

## 🎯 Diferencias con la Versión Original

| Aspecto | Original | Moderna |
|---------|----------|---------|
| **Fondo** | Negro sólido | Negro con gradientes animados |
| **Tipografía** | Roboto + Dancing Script | Inter + Playfair Display |
| **Efectos** | Básicos | Glassmorphism + animaciones |
| **Botones** | Verde sólido | Gradientes rosa/púrpura |
| **Tarjetas** | Sin fondo | Glassmorphism con blur |
| **Hover** | Básico | Transformaciones 3D |

## 🚀 Despliegue en Netlify

### Método 1: Netlify CLI (Recomendado)

```bash
# Instalar Netlify CLI
npm install -g netlify-cli

# Build del proyecto
npm install
npm run build

# Deploy
netlify deploy --prod --dir=dist
```

### Método 2: Arrastrar y soltar

1. Ejecutar: `npm install && npm run build`
2. Ir a https://app.netlify.com/drop
3. Arrastrar la carpeta `dist/`

### Método 3: Git + Netlify

1. Subir el proyecto a GitHub
2. Conectar el repositorio en Netlify
3. Build settings:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`

## 🔧 Desarrollo Local

```bash
npm install
npm run dev
```

Abre [http://localhost:4321](http://localhost:4321)

## 🎨 Personalización

### Colores

Edita las variables CSS en `src/layouts/Layout.astro`:

```css
:root {
  --color-accent-rose: #ff6b9d;
  --color-accent-purple: #c084fc;
  /* ... más colores ... */
}
```

### Animaciones

Las animaciones de los orbes flotantes pueden ajustarse modificando:

```css
@keyframes float {
  /* Personaliza aquí */
}
```

## 📊 Ventajas del Diseño Moderno

- ✅ **Mayor engagement** visual
- ✅ **Mejor conversión** con CTAs destacados
- ✅ **Aspecto premium** que inspira confianza
- ✅ **Responsive** perfecto en todos los dispositivos
- ✅ **Performance optimizado** con Astro

## 📝 Notas

Esta es la **versión moderna mejorada**. Para el clon fiel del diseño original, consulta el proyecto `amoresligados-original`.

---

**Creado por:** MiniMax Agent  
**Fecha:** 1 de noviembre de 2025  
**Base:** Contenido original del Wayback Machine  
**Diseño:** Moderno y contemporáneo
