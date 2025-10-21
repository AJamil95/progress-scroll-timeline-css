# Barra de Progreso de Desplazamiento

Una barra de progreso que muestra cuánto has avanzado en el desplazamiento de la página. La barra de progreso está implementada usando CSS puro con la nueva propiedad `animation-timeline`, sin necesidad de JavaScript.

## Características

- Barra de progreso limpia en la parte superior de la página
- Se actualiza automáticamente según la posición del scroll
- Animación suave
- No requiere JavaScript
- Utiliza el moderno `animation-timeline` de CSS

## Cómo funciona

La implementación utiliza la nueva función scroll-timeline de CSS, que permite sincronizar animaciones con la posición de desplazamiento de un elemento. Componentes principales:

1. Un contenedor fijo para la barra de progreso en la parte superior
2. Un elemento de barra de progreso animado que crece de izquierda a derecha
3. La propiedad `animation-timeline` vinculada al progreso de desplazamiento del documento

## Detalles de Implementación CSS

La barra de progreso utiliza estas propiedades CSS clave:

```css
.progress-bar {
  animation: progress auto linear;
  animation-timeline: scroll();
}
```

La función `scroll()` rastrea la posición de desplazamiento del viewport, mientras que la duración `auto` asegura que el progreso de la animación coincida con el porcentaje de desplazamiento.

## Compatibilidad con Navegadores

Esta función requiere soporte para animaciones CSS scroll-timeline. Actualmente compatible con:

- Chrome (y navegadores basados en Chromium) con características experimentales habilitadas
- Firefox con flags habilitados

## Uso

¡Simplemente incluye el CSS en tu proyecto y agrega los elementos HTML de la barra de progreso! No se necesita configuración de JavaScript.
