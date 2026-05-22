# Aura Dental Studio — plantilla dental editorial

Landing demo para clínica dental moderna. Estética **Soft Editorial Cream + Sage**
inspirada en tableros Pinterest 2026 (Zen Dental Studio, MIRA Dental, etc.).
Distinta a las plantillas existentes del repo (Japandi, Marfil).

## Sistema visual

| Token         | Valor       |
|---------------|-------------|
| Background    | `#FBF7F0` cream |
| Surface       | `#FDFAF4` off-white |
| Sage accent   | `#8A9A85` |
| Peach accent  | `#E9A781` |
| Ink           | `#1F2117` |
| Display font  | Fraunces (variable serif) |
| Body font     | Inter |
| Radius        | 12 / 20 / 32 / pill |

## Stack

- HTML5 semántico + `<details>` para FAQ accordion.
- CSS vanilla con custom properties · ~470 líneas en [assets/css/styles.css](assets/css/styles.css).
- Sin frameworks, sin build. Listo para abrir en navegador.
- IntersectionObserver para revelar bloques en scroll.
- Fuentes desde Google Fonts (preconnect ya configurado).
- Imágenes Unsplash hotlink (reemplazar por foto real al entregar).

## Secciones

1. Nav sticky con blur + CTA reservar
2. Hero split (titular serif + foto 4:5 + badge "12+ años")
3. Tira de confianza (4 stats)
4. Servicios — 6 cards con iconos SVG inline
5. Filosofía — split con 3 pilares numerados
6. Equipo — 3 doctores sobre fondo ink oscuro
7. Testimonios — 3 quotes serif grandes
8. Tour visual — galería 5 fotos
9. FAQ — accordion 5 preguntas
10. CTA final — gradient peach+sage
11. Footer ink oscuro con 4 columnas

## Personalizar antes de entregar

1. **Nombre y favicon** — cambia "Aura" y los acentos.
2. **Imágenes** — reemplaza los hotlinks Unsplash en `index.html` por fotos reales del consultorio.
3. **Teléfono / dirección / email** — busca `+51 900 000 000`, `Av. Ejemplo 123`, `hola@auradental.demo`.
4. **WhatsApp link** — busca `wa.me/51900000000` y pon el número real.
5. **Testimonios** — pega 3 reseñas reales de Google.
6. **Doctores** — fotos + bios reales.
7. **Schema.org JSON-LD** — al final del `<head>`, ajusta datos.
8. **Robots** — `robots.txt` está bloqueado por ser demo. Quitarlo al desplegar real.

## Deploy

Drop and go a cualquier static host (GitHub Pages, Netlify, Vercel).
Sin dependencias, sub-3s en cualquier red mediana.

```bash
# Para preview local
cd sitios/aura-dental
python -m http.server 8080
# → http://localhost:8080
```
