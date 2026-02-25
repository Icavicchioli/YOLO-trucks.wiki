<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📚 GitHub Wiki — YOLO Trucks Depot Monitor</h1><hr><h1>1️⃣ Home</h1><h2>Project Overview</h2><p><strong>YOLO-trucks — Truck Depot Occupancy Control</strong></p><p>Sistema de monitoreo en tiempo real para control de ocupación de depósitos mediante:</p><ul><li><p>Detección de objetos con YOLOv8</p></li><li><p>Evaluación de zonas (ocupado / libre / warning)</p></li><li><p>Registro de eventos RFID (ingreso / egreso)</p></li><li><p>Interfaz gráfica en Tkinter</p></li></ul><p>Entrypoint principal:</p><pre><code class="language-python">from gui_app import DepotMonitorApp
</code></pre><p>La aplicación principal es <code inline="">DepotMonitorApp</code>, implementada en:</p><pre><code>gui_app.py
</code></pre><hr><h1>2️⃣ Architecture</h1><h2>High-Level Architecture</h2><pre><code>Camera → OpenCV → YOLO (Ultralytics) → Detection objects
                                   ↓
                              Zone evaluation
                                   ↓
                             GUI rendering (Tkinter)
                                   ↓
                             Depot status cards
                                   ↓
                             RFID event logging
</code></pre><h3>Core Modules</h3>
Module | Responsibility
-- | --
main.py | Bootstrap y loop principal
gui_app.py | UI, loop de video, overlays, integración total
detector.py | Inferencia YOLO + evaluación de zonas
zones.py | Definición, persistencia y utilidades de zonas
rfid_log.py | Persistencia CSV de eventos RFID
app_config.py | Configuración central del sistema

<hr><h1>8️⃣ Performance Tuning</h1><h2>Sin GPU</h2><ul><li><p>Usar <code inline="">yolov8n.pt</code></p></li><li><p><code inline="">TARGET_DPS = 2</code></p></li><li><p>Reducir <code inline="">FRAME_WIDTH</code></p></li></ul><h2>Con GPU</h2><ul><li><p><code inline="">yolov8m</code> o superior</p></li><li><p>Aumentar <code inline="">TARGET_DPS</code></p></li><li><p>Aumentar <code inline="">IMG_SIZE</code></p></li></ul><hr><h1>9️⃣ Known Limitations</h1><ol><li><p>No tracking real multi-frame (solo TTL)</p></li><li><p>No ID persistente por objeto</p></li><li><p>Algunas releases no soportan RFID, solo el modo manual</p></li><li><p>No calibración automática de zonas</p></li><li><p>Dependencia en centroid, no IoU</p></li><li><p>No soporte multi-cámara simultáneo</p></li><li></li></ol><hr><h1>🔟 Future improvements</h1><ul><li><p>Tracking con SORT / ByteTrack</p></li><li><p>Persistencia en base de datos</p></li><li><p>REST API para dashboard externo</p></li><li><p>Exportación de métricas</p></li><li><p>Soporte multi-depot</p></li></ul></body></html><!--EndFragment-->
</body>
</html>