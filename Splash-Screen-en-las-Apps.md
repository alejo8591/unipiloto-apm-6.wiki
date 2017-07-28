# App Splash Screen Sizes

## Android

### Formatos

**9-Patch PNG** _(recomendado)_

### Dimensiones

- LDPI:
  - Portrait: **200x320px**
  - Landscape: **320x200px**
- MDPI:
  - Portrait: **320x480px**
  - Landscape: **480x320px**
- HDPI:
  - Portrait: **480x800px**
  - Landscape: **800x480px**
- XHDPI:
  - Portrait: **720px1280px**
  - Landscape: **1280x720px**
- XXHDPI:
  - Portrait: **960px1600px**
  - Landscape: **1600x960px**
- XXXHDPI:
  - Portrait: **1280px1920px**
  - Landscape: **1920x1280px**

## iOS

### Formato

**PNG** _(recomendado)_

### Dimensiones

- Tablet (iPad)
  - Non-Retina (1x)
    - Portrait: **768x1024px**
    - Landscape: **1024x768px**
  - Retina (2x)
    - Portrait: **1536x2048px**
    - Landscape: **2048x1536px**
- Handheld (iPhone, iPod)
  - Non-Retina (1x)
    - Portrait: **320x480px**
    - Landscape: **480x320px**
  - Retina (2x)
    - Portrait: **640x960px**
    - Landscape: **960x640px**
  - iPhone 5 Retina (2x)
    - Portrait: **640x1136px**
    - Landscape: **1136x640px**
  - iPhone 6 (2x)
    - Portrait: **750x1334px**
    - Landscape: **1334x750px**
  - iPhone 6 Plus (3x)
    - Portrait: **1080x1920px**
    - Landscape: **1920x1080px**

### Notas

De acuerdo con las pautas de aplicación de Apple, una aplicación  en iPad no debe ocultar la barra de estado, mientras que una aplicación iPhone debe ocultar la barra de estado.

Las dimensiones anteriores son por supuesto que ha elegido seguir esta recomendación. Si elige un camino diferente, entonces usted debe aumentar o disminuir la altura de la imagen en función del tamaño de la barra de estado.

Una aplicación para el iPhone debería incluir una imagen lanzamiento en orientación vertical; una aplicación para iPad debe incluir una imagen lanzamiento una imagen lanzamiento en orientación vertical **y** en orientación horizontal. Esto significa que no todos los formatos mencionados anteriormente son **requeridos**.

## Windows Phone

### Formato

**JPG** _(requerido)_

### Dimensiones

- Portait: **480x800px**
- Landscape: unsupported

### Notas

* La pantalla de bienvenida se representa con una imagen de 16-bit.
  * Se recomienda el uso de un fondo de color sólido para evitar el efecto de banding.