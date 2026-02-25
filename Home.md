# YOLO Trucks — GitHub Wiki

---

## Home

### Project Overview

**YOLO-trucks — Truck Depot Occupancy Control**

Sistema de monitoreo en tiempo real para control de ocupación de depósitos mediante:

- Detección de objetos con YOLOv8
- Evaluación de zonas (ocupado / libre / warning)
- Registro de eventos RFID (ingreso / egreso)
- Interfaz gráfica en Tkinter

Entrypoint principal:

```python
from gui_app import DepotMonitorApp
```

La aplicación principal es `DepotMonitorApp`, implementada en:

```
gui_app.py
```

---

## Architecture

### High-Level Architecture

```
Camera → OpenCV → YOLO (Ultralytics) → Detection objects
                                   ↓
                              Zone evaluation
                                   ↓
                             GUI rendering (Tkinter)
                                   ↓
                             Depot status cards
                                   ↓
                             RFID event logging
```

### Core Modules

| Module          | Responsibility                                 |
|-----------------|----------------------------------------------|
| `main.py`       | Bootstrap y loop principal                     |
| `gui_app.py`    | UI, loop de video, overlays, integración total |
| `detector.py`   | Inferencia YOLO + evaluación de zonas          |
| `zones.py`      | Definición, persistencia y utilidades de zonas |
| `rfid_log.py`   | Persistencia CSV de eventos RFID               |
| `app_config.py` | Configuración central del sistema              |

---

## Detection Engine

### DepotDetector

Ubicado en:

```
detector.py
```

#### Inicialización

```python
self.model = YOLO(model_path)
```

Parámetros clave:

- `model_path`
- `conf_threshold`
- `img_size`
- `allowed_labels`

---

### Detection Flow

```python
result = self.model(frame, imgsz=self.img_size, conf=self.conf_threshold)
```

Para cada bounding box:

- Se calcula centroid
- Se filtra por `ALLOWED_LABELS`
- Se devuelve objeto `Detection`

```python
@dataclass
class Detection:
    label: str
    confidence: float
    bbox: List[int]
    centroid: tuple[int, int]
```

---

## Zone Evaluation Logic

### Zone Keys

```python
TRUCK_ZONE_KEYS = ("truck_space_1", "truck_space_2", "truck_space_3")
```

Persistidas en:

```
zones.json
```

---

### Evaluation Rules

En `DepotDetector.evaluate()`:

- Si hay `truck` dentro de zona → `occupied`
- Si hay objeto distinto de `truck` dentro de zona → `warning`
- Si no hay nada → `free`

Estados posibles:

```
"warning" | "occupied" | "free"
```

---

## GUI System

### Main Class

```python
class DepotMonitorApp(tk.Tk)
```

### Responsibilities

- Camera handling (OpenCV backends)
- Frame scheduling
- Detection throttling (`TARGET_DPS`)
- Overlay rendering
- Zone editor
- RFID integration
- Depot state cards

---

### Detection Rate Control

```python
TARGET_DPS = 2
```

El sistema limita la inferencia para evitar saturar CPU.

---

### Detection Persistence (Anti-Flicker)

```python
DETECTION_TTL_FRAMES = 10
```

Tracks temporales:

```python
class DetectionTrack:
    detection: Detection
    ttl_frames: int
```

Esto evita parpadeo cuando YOLO pierde un frame.

---

## RFID Subsystem

### CSV Storage

Archivo:

```
rfid_log.py
```

#### Headers

```python
CSV_HEADERS = ["timestamp", "event", "tag_id", "notes"]
```

#### Agregar evento

```python
add_rfid_event(path, event, tag_id)
```

Eventos soportados:

- `ingress`
- `egress`

---

### Serial Bridge

Inicialización en GUI:

```python
self.rfid_bridge = RFIDSerialBridge(...)
```

Controlado por configuración:

```python
RFID_SERIAL_AUTOSTART
RFID_SERIAL_PORT
RFID_SERIAL_BAUDRATE
```

---

## Configuration

Archivo central:

```
app_config.py
```

### Parámetros críticos

| Variable         | Impacto                |
|------------------|------------------------|
| `CONF_THRESHOLD` | Sensibilidad detección |
| `IMG_SIZE`       | Velocidad vs precisión |
| `TARGET_DPS`     | Carga CPU              |
| `FRAME_WIDTH`    | Resolución UI          |
| `MODEL_PATH`     | Modelo activo          |

---

## Performance Tuning

### Sin GPU

- Usar `yolov8n.pt`
- `TARGET_DPS = 2`
- Reducir `FRAME_WIDTH`

### Con GPU

- `yolov8m` o superior
- Aumentar `TARGET_DPS`
- Aumentar `IMG_SIZE`

---

## Known Limitations

1. No tracking real multi-frame (solo TTL)
2. No ID persistente por objeto
3. No calibración automática de zonas
4. Dependencia en centroid, no IoU
5. No soporte multi-cámara simultáneo
6. Ciertas releases solo soportan RFID manual

---

## Future Improvements

- Tracking con SORT / ByteTrack
- Persistencia en base de datos
- REST API para dashboard externo
- Exportación de métricas
- Soporte multi-depot

