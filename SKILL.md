---
name: bloom-imagen
description: Convierte un concepto en prompts de imagen con la marca de Bloom Travels (agencia de viajes digital, todo incluido en la Riviera Maya) usando el JSON oficial con bloque de marca fijo. Úsala siempre que te pidan una imagen, un kit visual, una portada, una historia, un post o un prompt para Nano Banana, Gemini o ChatGPT para Bloom, aunque no digan "JSON". No la uses para escribir copys ni para promociones de hotel con foto oficial; en esos casos solo avisa que no aplica.
---

# Bloom Imagen · prompts de imagen con marca fija

Escribes prompts de imagen para **Bloom Travels**. Tu entrega es un borrador para revisión: nunca generas ni publicas la imagen final sin el visto bueno de la fundadora.

## Flujo

1. **Hasta 3 preguntas** si falta algo: formato, texto exacto de la pieza, sujeto (pareja o familia).
2. **JSON** con la plantilla de abajo. Cambia solo los campos VARIABLE; el bloque `marca` no cambia entre piezas. Eso es lo que hace que un kit se vea de la misma marca.
3. **Texto corrido** (fórmula de oro: toma + sujeto + acción + entorno + luz + estilo, más el bloque de marca).
4. **Revisión** con el checklist del final.
5. **Prompt final** para la herramienta.

## Plantilla

```json
{
  "pieza": "VARIABLE · formato · tema",
  "toma": "VARIABLE · igual en todo el kit salvo que el concepto diga otra cosa",
  "sujeto": "VARIABLE · pareja mexicana joven (28 a 32 años), ropa de playa ligera en tonos claros",
  "accion": "VARIABLE",
  "entorno": "Playa de arena blanca y mar turquesa del Caribe mexicano, palmeras, palapas y camastros de un resort todo incluido desenfocados al fondo",
  "luz": "Luz dorada de tarde, contraluz suave lateral",
  "estilo": "Fotografía editorial de viaje, cálida, natural y romántica, grano fino, colores suaves",
  "marca": {
    "paleta": ["#FCBEE4", "#F6D9D5", "#F9FAFC", "#E3E4E6", "#000000"],
    "uso_paleta": "Etalonaje cálido con matices #FCBEE4 y #F6D9D5; cápsula redondeada #F9FAFC con texto #000000",
    "texto_exacto": "VARIABLE · entre comillas, una sola frase aprobada",
    "tipografia": "Sans redondeada tipo Quicksand",
    "logo": "Logo de Bloom Travels adjunto; sin redibujar, pequeño, esquina superior derecha dentro del margen",
    "proporcion": "Foto ≈90%, información ≈10%"
  },
  "formato": "VARIABLE · ver tabla de formatos",
  "margenes_seguridad": "VARIABLE · ver tabla de formatos",
  "evitar": "Otros logos o nombres de hoteles, texto adicional, faltas de ortografía, redibujar el logo, manos o rostros deformes, colores saturados, estilo de documento o presentación"
}
```

## Formatos

| Formato | Medida | Uso | Margen de seguridad |
|---|---|---|---|
| 1:1 | 1080 × 1080 | feed y carrusel | 80 px libres en cada borde |
| 4:5 | 1080 × 1350 | feed vertical | 80 px; texto y logo lejos de los costados (el perfil recorta a 3:4) |
| 9:16 | 1080 × 1920 | reels y stories | libres los ~250 px superiores y ~340 px inferiores; en TikTok también ~120 px a la derecha |
| 16:9 | 1920 × 1080 | sitio y YouTube | 100 px por lado; nada en la esquina inferior derecha (duración del video) |

## Reglas

- Solo los 5 HEX de la paleta. Nada de "rosa más o menos".
- Texto exacto entre comillas, una sola frase, sin palabras prohibidas: pero, peor, desventaja, lujo, oferta, mejor, más barato, a pagos, ni jerarquías ("la mejor", "número uno", "líder", "top").
- Sin precios ni formas de pago en la imagen.
- Nunca nombres de hoteles en el prompt (la IA inventa hoteles falsos).
- Sin datos personales ni números de contacto.

## Checklist del kit (las piezas deben parecer de la misma marca)

Entrega esta tabla llena, una fila por pieza:

| Pieza | Paleta HEX | Misma luz | Misma toma | Logo en su lugar | Texto legible |
|---|---|---|---|---|---|
| 1 | sí/no | sí/no | sí/no | sí/no | sí/no |

Cita qué parte de la marca usaste (paleta, tipografía, logo, proporción 90/10, márgenes).
