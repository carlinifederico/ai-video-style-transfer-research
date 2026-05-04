# AI Video Style Transfer — 3D Realista → 3D Painterly

Investigación de pipeline AI (mayo 2026) para convertir video con estética 3D realista a estética 3D con texturas painterly, preservando motion VFX-grade.

## Restricciones evaluadas

- **Fidelidad de motion**: pixel-exact (cámara/poses 1:1 con el original)
- **Longitud por clip**: 30–60 segundos
- **Resolución final**: 1080p nativo

## Pipeline recomendado

**Krea (keyframes painterly) → ComfyUI VACE Wan 2.2 (motor video) → DaVinci/Premiere (stitch).**

VACE Wan 2.2 con Depth + Canny ControlNet es la única ruta abierta hoy que combina:

- Pixel-exact motion preservation (geometría bloqueada por depth+canny)
- Sin techo duro de duración (segmentado con anchor frames)
- 1080p nativo

Cloud-only se usa como fallback rápido (Krea Video Restyle 12s) o plan B (Runway Aleph 5s + stitch).

## Sitio

Ver el deliverable visual completo en GitHub Pages: **[https://carlinifederico.github.io/ai-video-style-transfer-research/](https://carlinifederico.github.io/ai-video-style-transfer-research/)**

Incluye:

- Comparativa de 6 herramientas (VACE Wan 2.2, Krea, Runway Aleph, Kling/Sora, Luma, DomoAI)
- Workflow paso a paso con prompts y nodos ComfyUI
- Stack técnico (GPU, modelos, custom nodes, tiempos de render)
- Plan de verificación con shot piloto de 5s
- Fuentes documentales

## Estructura

```
ai-video-style-transfer-research/
├── index.html      # Single-page con tabs (theme dark TUNINGIN)
├── README.md       # Este archivo
└── .nojekyll       # Skip Jekyll en GitHub Pages
```
