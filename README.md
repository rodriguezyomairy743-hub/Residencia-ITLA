# Residencia ITLA – Documentación del Sistema

Página web estática, hecha con HTML y CSS, que reúne los manuales del sistema de residencia del Instituto Tecnológico de las Américas (ITLA).

**Autores:** 
Yomairy Mercedes – Matrícula 2026-0084
Wilkin Matos - Matricula 2026-1162
Alondra Alcantara - Matricula 2026-0149
Christopher Sosa - Matricula 2026-0199
Breidy Martinez - Matricula 2026-0189
Joshua Mariano - Matricula 2026-0119

## Contenido de la página

- **Encabezado** con el logo y el menú: Sobre nosotros, Soporte e Inicio.
- **Portada** con la imagen de la residencia y el botón *Explorar manuales*.
- **Manuales disponibles**, en 4 tarjetas con botón *Ver manual +*:
  - Manual de usuario
  - Manual de implementación
  - Manual de administrador
  - Manual de desarrollador
- **Sobre nosotros** y **Soporte**, con información de contacto.

## Estructura del proyecto

```
residencia-itla/
├── index.html      # Estructura de la página
├── styles.css      # Estilos y diseño responsive
├── img/            # Imágenes (portada y tarjetas)
├── manuales/       # PDFs de cada manual
└── README.md
```

### Imágenes esperadas en `img/`

| Archivo | Uso |
|---|---|
| `residencia.jpg` | Portada |
| `usuario.jpg` | Tarjeta Manual de usuario |
| `implementacion.jpg` | Tarjeta Manual de implementación |
| `administrador.jpg` | Tarjeta Manual de administrador |
| `desarrollador.jpg` | Tarjeta Manual de desarrollador |

### PDFs esperados en `manuales/`

`manual-usuario.pdf`, `manual-implementacion.pdf`, `manual-administrador.pdf` y `manual-desarrollador.pdf`.

## Botones y navegación

| Botón | Destino |
|---|---|
| Inicio | Parte superior de la página |
| Sobre nosotros | Sección "Sobre nosotros" |
| Soporte | Sección "Soporte" |
| Explorar manuales | Sección "Manuales disponibles" |
| Ver manual + | PDF correspondiente en `manuales/` (se abre en otra pestaña) |

## Cómo ejecutarla

1. Descarga o clona la carpeta completa.
2. Abre `index.html` en cualquier navegador. No necesita instalación ni servidor.

## Tecnologías

- HTML5
- CSS3 (Grid, Flexbox, variables CSS y media queries)
- Tipografías Italiana y Kumbh Sans (Google Fonts)

## Diseño

- Fondo gris claro, botones marrones y tarjetas con borde negro redondeado.
- Responsive: 4 columnas en pantalla grande, 2 en tablet y 1 en celular.
