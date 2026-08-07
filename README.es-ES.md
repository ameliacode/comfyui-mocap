

# ComfyUI-SMPLx Estimator

[![GitHub Stars](https://img.shields.io/github/stars/ameliacode/ComfyUI-SMPLx-Estimator?style=flat)](https://github.com/ameliacode/ComfyUI-SMPLx-Estimator/stargazers)
[![License: Non-Commercial](https://img.shields.io/badge/License-Research%20%2F%20Non--Commercial-red.svg)](#license)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)

Estimación de **SMPL-X** a partir de una sola imagen para ComfyUI: recupera un modelo corporal completo y expresivo a partir de una foto, refínalo en un editor 3D interactivo y exporta mapas de ControlNet o una malla. Usa tu propio estimador: **NLF** (cuerpo robusto), **Multi-HMR** (cuerpo completo expresivo), **Multi-HMR2** (multipersona centrado en cámara, Anny→SMPL-X), **WiLoR** (manos dedicadas) y **SMIRK** (rostro dedicado).


![](assets/figure1.jpg)

```
Load SMPLx ─smplx_model─┬─► Load NLF ─model─► Body: NLF ─┐
                        ├─► Load Multi-HMR ─model─► Full Body: Multi-HMR ─┤
                        └─► Load Multi-HMR2 ─model─► Full Body: Multi-HMR2 ─┤
Load WiLoR ─model─► Hand: WiLoR ──(smplx_hands)──► Body: NLF               │
Load SMIRK ─model─► Face: SMIRK ──(smplx_face)───► Body: NLF               │
                                                                         ▼
                                         SMPL-X Editor ─mesh_data─► Export Mesh
                                         └─► pose / depth / normal / canny
```

## Nodos

| Nodo | Descripción |
|---|---|
| **Load SMPLx** | Carga el modelo corporal SMPL-X (carpeta `local` o `huggingface`) → `smplx_model`. |
| **Load NLF** | Carga el estimador NLF → `model`. |
| **Load Multi-HMR** | Carga el estimador Multi-HMR → `model`. |
| **Load Multi-HMR2** | Carga el estimador Multi-HMR2 (Anny) → `model`. El checkpoint se descarga automáticamente desde Naver. |
| **Load WiLoR** | Carga el modelo de manos WiLoR + detector → `model`. |
| **Load SMIRK** | Carga el codificador de expresión SMIRK → `model`. |
| **Body: NLF** | Cuerpo robusto a partir de una sola imagen → SMPL-X (forma neutra, manos planas). Opcional `smplx_hands`, `smplx_face`. |
| **Full Body: Multi-HMR** | SMPL-X corporal completo y expresivo en un solo paso (cuerpo + manos + rostro). |
| **Full Body: Multi-HMR2** | Detección multipersona basada en DETR + recuperación de malla centrada en cámara (modelo Anny), puenteada a SMPL-X mediante un ajuste de malla registrada (betas ajustados + cuerpo + manos; persona más grande). Opcional `smplx_hands`, `smplx_face`. |
| **Hand: WiLoR** | Reconstrucción de manos en entornos naturales → pose de mano SMPL-X (alimenta `smplx_hands`). |
| **Face: SMIRK** | Captura dedicada de expresión facial → mandíbula + expresión SMPL-X (alimenta `smplx_face`). |
| **SMPL-X Editor** | Editor 3D interactivo: arrastra articulaciones del cuerpo/dedos (resolución IK), edita `betas`/expresión, renderiza `pose`/`depth`/`normal`/`canny` desde la vista. Genera `mesh_data`. |
| **Export Mesh** | Escribe `mesh_data` a `obj` / `ply` / `glb` en la carpeta de salida → `file_path`. |

## Instalación

### ComfyUI Manager (recomendado)

1. Abre **ComfyUI Manager**
2. Busca `SMPLx Estimator`
3. Haz clic en **Install**, luego reinicia ComfyUI

### Manual

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/ameliacode/ComfyUI-SMPLx-Estimator.git
cd ComfyUI-SMPLx-Estimator
pip install -r requirements.txt
python install.py
```

Reinicia ComfyUI después de la instalación. No se necesitan herramientas de compilación CUDA ni PyTorch3D: el renderizador de mapas de control es puro NumPy/OpenCV y se ejecuta en cualquier configuración torch/CUDA.

## Modelos y pesos

Los pesos **no están incluidos** (tamaño + licencia). Descarga lo que necesites y colócalo en `ComfyUI/models/<folder>/`. Los cargadores los resuelven automáticamente desde allí (`model_source = local`), o los obtienen desde un repositorio de HuggingFace (`model_source = huggingface`, con un `hf_token` opcional).

| Modelo | Archivo(s) | Ubicar en | Licencia | Fuente |
|---|---|---|---|---|
| **SMPL-X** *(requerido)* | `SMPLX_NEUTRAL.npz` (+ `MALE`/`FEMALE`) | `models/smplx/` | MPI — **requiere registro** | [smpl-x.is.tue.mpg.de](https://smpl-x.is.tue.mpg.de/) |
| **NLF** | `nlf_l_multi_0.3.2.torchscript` | `models/nlf/` | CC-BY-NC | [isarandi/nlf](https://github.com/isarandi/nlf/releases) |
| **Multi-HMR** | `multiHMR_896_L.pt` | `models/multihmr/` | Licencia no comercial NAVER | [naver/multi-hmr](https://github.com/naver/multi-hmr) (aceptar licencia) |
| **Multi-HMR2** | `multihmr2.pt` | `models/multihmr2/` | Licencia no comercial NAVER | descarga automática desde [naver/multi-hmr2](https://github.com/naver/multi-hmr2); datos Anny↔SMPL-X obtenidos por `anny` (no comercial) |
| **WiLoR** | `wilor_final.ckpt`, `detector.pt` | `models/wilor/` | CC-BY-NC-ND | [WiLoR en HuggingFace](https://huggingface.co/spaces/rolpotamias/WiLoR) |
| **MANO** *(para WiLoR)* | `MANO_LEFT.pkl`, `MANO_RIGHT.pkl` | `<node>/vendor/WiLoR/mano_data/` | MPI — **requiere registro** | [mano.is.tue.mpg.de](https://mano.is.tue.mpg.de/) |
| **SMIRK** | `SMIRK_em1.pt` | `models/smirk/` | MIT (código) · impulsa FLAME (no comercial) | [georgeretsi/smirk](https://github.com/georgeretsi/smirk) |

> **SMPL-X y MANO requieren registro** y no se pueden descargar automáticamente: regístrate, luego coloca los archivos manualmente. Los cargadores mostrarán un mensaje claro indicándote esto si falta un archivo.

## Uso

1. Añade **Load SMPLx** (por defecto `models/smplx/`). Conecta su salida `smplx_model`.
2. Añade un cargador de estimador + estimador:
   - **Load NLF → Body: NLF** para cuerpo/pose global robusta (solo GPU), o
   - **Load Multi-HMR → Full Body: Multi-HMR** para cuerpo + manos + expresión en un solo paso (también se ejecuta en CPU), o
   - **Load Multi-HMR2 → Full Body: Multi-HMR2** para el modelo multipersona centrado en cámara más reciente (Anny → ajuste de malla registrada SMPL-X; forma ajustada + cuerpo + manos, persona más grande en la vista). El checkpoint se descarga automáticamente en la primera carga.
3. *(Opcional, para manos nítidas con NLF)* **Load WiLoR → Hand: WiLoR**, y conecta su salida a `smplx_hands` de **Body: NLF**.
   *(Opcional, para expresión facial con NLF)* **Load SMIRK → Face: SMIRK** en un recorte facial, y conecta su salida a `smplx_face` de **Body: NLF**.
4. Conecta el `smplx` del estimador al **SMPL-X Editor**:
   - Arrastra articulaciones del cuerpo/dedos (resolución IK), edita `betas` (forma) y `expression`.
   - Rota la cámara: las salidas `pose`/`depth`/`normal`/`canny` se renderizan desde ese punto de vista (listo para ControlNet).
5. Conecta `mesh_data` del editor a **Export Mesh** para guardar un `.obj` / `.ply` / `.glb`.

> **Inicio rápido:** arrastra [`example_workflows/smplx_multihmr_example.json`](example_workflows/smplx_multihmr_example.json) a ComfyUI, coloca tu propia imagen (reemplaza `example.png`) y ejecuta la cola (Queue).

## Licencia

El código wrapper es **MIT** ([LICENSE](LICENSE)). Los estimadores incluidos y los pesos del modelo mantienen sus propias licencias **no comerciales** (ver la tabla [Modelos y pesos](#models--weights)), por lo que el paquete y sus salidas son únicamente para **uso de investigación / no comercial**. Cita y cumple con cada licencia original.

## Atribución

Este paquete incluye código fuente de estimadores de terceros (clonado en `vendor/` por `install.py`) y carga pesos de terceros, cada uno bajo su propia licencia:

- **Multi-HMR** — NAVER Corp. · CC BY-NC-SA 4.0 · [repo](https://github.com/naver/multi-hmr) · *Multi-HMR* (ECCV 2024)
- **Multi-HMR 2** — NAVER Corp. · Licencia Naver (ckpt no comercial) · [repo](https://github.com/naver/multi-hmr2) · *Multi-HMR 2* (arXiv 2606.14841) · modelo corporal: [Anny](https://github.com/naver/anny) (código Apache 2.0; datos de topología SMPL-X no comerciales)
- **WiLoR** — Potamias et al. · CC BY-NC-ND 4.0 (sin derivados) · [repo](https://github.com/rolpotamias/WiLoR) · *WiLoR* (2024)
- **NLF** — Sárándi & Pons-Moll · CC BY-NC 4.0 · [repo](https://github.com/isarandi/nlf) · *Neural Localizer Fields* (NeurIPS 2024)
- **SMIRK** — Retsinas et al. · Código MIT (impulsa FLAME no comercial) · [repo](https://github.com/georgeretsi/smirk) · *SMIRK* (CVPR 2024)
- **SMPL-X / MANO** — Max Planck Institute — requiere registro · [smpl-x](https://smpl-x.is.tue.mpg.de/) · [mano](https://mano.is.tue.mpg.de/)

## Agradecimientos

- Visor 3D basado en [comfy-3d-viewers](https://github.com/PozzettiAndrea/comfy-3d-viewers); interfaz del editor inspirada en [ComfyUI-SAM3DBody](https://github.com/PozzettiAndrea/ComfyUI-SAM3DBody)
- Gracias a los autores de los modelos anteriores por compartir su trabajo con la comunidad de investigación.
