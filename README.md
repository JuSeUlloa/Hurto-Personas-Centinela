# 🛰️ Proyecto Centinela · Deep Learning — Fases 1, 2 y 3

**Universidad Santo Tomás · Maestría en Ciencia de Datos · Profundización I: Redes Neuronales — Deep Learning (EA-N-F-004)**
**Equipo**: Yeison David Toro · Juan Sebastián Ulloa
**Alerta temprana del repunte mensual de hurtos a personas** por municipio (Colombia) — la tasa del mes supera el **P75 de la propia historia del municipio**.

| Fase | Qué construye | Estado |
|---|---|---|
| **F1** (MLP tabular) | Línea base con features tabulares → MLP → regla P75 | ✅ entregada (recall alerta 0,42) |
| **F2** (multimodal) | CNN de luz nocturna + GRU de serie + fusión; herramienta funcional | ✅ completa (corregida tras revisión externa) |
| **F3** (industrialización) | Pipeline dual, GPU/AMP, ONNX/INT8/LiteRT, API REST, despliegue en borde | 🔨 en curso — **entrega: 4-dic-2026 23:59 (Colombia)** |

---

## 1 · Fase 1 — Línea base (MLP)

- **Formulación ganadora**: features tabulares (3 rezagos, medias 3/6, diferencia) → MLP 2×16 → tasa estimada → **regla del P75** del propio municipio.
- **Decisiones documentadas** (bitácora E-1…E-7): Adam lr 0,01 (barrido con evidencia) · `BCEWithLogitsLoss(pos_weight≈3,2)` para el costo asimétrico FN/FP · experimento de sobreajuste+Dropout · **features de calendario retiradas** (la ablación mostró que eran contraproducentes: recall 0,02 vs 0,42 — primer caso de auditoría).
- **Cuaderno**: `02_scaffold_centinela_fase1.ipynb` · propuesta de datos: `propuesta-de-datos-fase1.md`.

## 2 · Fase 2 — Sistema multimodal

| Rama | Qué hace | Resultado |
|---|---|---|
| **A · CNN** | clasifica el tercil de población con el recorte de luz nocturna (VIIRS VNP46A3) | ResNet50 **0,577** · EfficientNet-B0 0,569 (azar 0,333) · Grad-CAM ✓ |
| **B · GRU** | pronostica la tasa del mes siguiente con la ventana de 6 pasos | **RMSE 9,55** vs ingenua t−1 13,48 (−29 %) · desvanecimiento evidenciado (RNN 21× peor) |
| **C · Fusión** | embeddings + cabeza → alerta | ablación calibrada → **diagnóstico**: señal de la serie invertida (AUC 0,38, reversión a la media) · imagen débil-positiva (0,59) |
| **Herramienta** | `alertar(municipio, mes)` → P(alerta) calibrada + decisión | ✅ funcional de punta a punta (AUC 0,571) |

**Correcciones por revisión externa (E-15)**: `meses_previos` en orden cronológico (la ingenua reportada era t−6 y la imagen era de t−6) · selección GRU/LSTM **por validación** (no por test) · métricas con tasa **absoluta** (el 28,93/31,02 estaba contaminado por unidades).

**Diagnóstico central (E-11)**: la calibración mueve el punto de operación pero no crea discriminación inexistente (F1 invariante al `pos_weight`, AUC invariante) → la mejora se dirige al **insumo** (features con reversión a la media), no a la calibración.

**Cuaderno**: `02_scaffold_centinela_fase2.ipynb` · bitácora: E-8…E-11 · evidencias: `bitacora/evidencia/`.

## 3 · Fase 3 — Industrialización (en curso)

**Qué se industrializa**: la rama visual (**EfficientNet-B0**, 16 MB — el checkpoint de Fase 2) al borde; la rama temporal (GRU) por **API REST**. La rúbrica evalúa la **industrialización, no la exactitud**.

| Componente | Detalle | Celda del cuaderno F3 |
|---|---|---|
| Evidencia de entorno | dispositivo + fecha + GPU/VRAM declarados | 1 |
| Pipeline dual | tf.data (cache→shuffle→batch→prefetch) **vs** PyTorch (num_workers+pin_memory+prefetch) — tiempos con y sin optimizaciones | 5–6 |
| Aumento | 4 justificadas (flip H, flip V, rotación, resized-crop) + **brillo descartada** (la luminancia ES la señal) + corrida corta 5 épocas con/sin + Mixup declarado | 8–12 |
| GPU + AMP | FP32 vs FP16 (pico VRAM + tiempo/época) · checkpoint doble (último/mejor + optimizador + scaler) · reanudación con curva continua | 13–14 |
| Edge | ONNX un archivo + paridad 1e-4 · INT8 (operadores verificados) · **Tabla Edge** (tamaño/latencia/F1/recall por clase) · LiteRT + contrato de entrada · inferencia real del borde | 15–22 |
| API temporal | GRU → ONNX → FastAPI **TestClient** con contrato cronológico (E-15) | 23–24 |
| Auditoría reproducible | el fallo E-12 se reproduce (versión IA vs corregida, misma medición) | 25–26 |
| Ficha de despliegue responsable | 9 campos, con el principio «control humano de las decisiones» del Marco ético traducido en decisión concreta | 27 |

---

## 🎥 4 · Material para el video

**Guion completo en [`video-fase3-guion.md`](./video-fase3-guion.md)** — las 6 partes en el orden de la rúbrica, cada una con su pregunta fija, la respuesta preparada con las cifras y celdas del proyecto, las pantallas a mostrar, la tabla de cifras a medir en Colab antes de grabar, y el checklist de grabación.

## 5 · Reproducibilidad

```bash
uv sync                                    # entorno (.venv, Python 3.14)
cp .env.example .env                       # credenciales NASA (nunca en el repo)
# Los datos se regeneran desde las fuentes primarias (ambas públicas):
#   hurtos → API del panel (bronze/gold)  ·  imágenes → NASA LAADS VNP46A3 (celda 10 de la Fase 2)
```

- Sin datos ni credenciales en el repo (política Ley 1581 + admisibilidad F3) · huellas de datos: bronze `e46ba559…` · gold `912b0add…` · semilla 42.
- Referencias: la lista de la actividad del docente (He 2016 · Tan y Le 2019 · Selvaraju 2017 · Hochreiter y Schmidhuber 1997 · Cho 2014 · Goodfellow 2016 · Baltrušaitis 2019).

---

## 6 · Archivos del proyecto

| Archivo | Qué es |
|---|---|
| `02_scaffold_centinela_fase1.ipynb` | F1: motor MLP + experimentos (E-1…E-7) |
| `02_scaffold_centinela_fase2.ipynb` | F2: ramas A/B/C + herramienta funcional + correcciones E-11/E-15 |
| `02_scaffold_centinela_fase3.ipynb` | F3: pipeline dual, AMP, ONNX/INT8/LiteRT, API, auditoría reproducible |
| `bitacora-ia.md` | bitácora E-1…E-15 + 2 fichas de auditoría |
| `bitacora/evidencia/` | salidas literales de las corridas de decisión |
| `propuesta-de-datos-fase1.md` | propuesta de datos (fuentes, licencias, ética) |
| `presentacion-fase2.md` | presentación F2 (4 partes + referencias) |

*(Nota: el README.md de la Fase 1 se conserva en el historial de git — este lo reemplaza como portada del repositorio.)*
