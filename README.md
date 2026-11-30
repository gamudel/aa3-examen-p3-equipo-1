# aa3-examen-p3-equipo-1

Examen del Parcial III de IN1042 (Aprendizaje Automático III) · Otoño 2026 · Grupo A7 · **Equipo 1**.

**Integrantes:**
- Gael Arturo Muñoz Delgado
- Fernando León Franco
- Rodrigo Mendoza Rodriguez

**Quién hizo qué:** (por integrante; debe verse también en los *commits*)
- **Gael Arturo Muñoz Delgado:** Problema 1 · CardioRitmo (`ecg/`): búsqueda con Optuna, elección, exportación a ONNX y cuantización INT8.
- **Fernando León Franco:** Problema 2 · TrasladoSeguro (`taxi/`): Q-learning, SARSA, evaluación del cliente y el episodio con lluvia.
- **Rodrigo Mendoza Rodriguez:** la página del celular (`docs/latidos/`), GitHub Pages y las pruebas y capturas en el celular.
- Los tres revisamos los dos problemas y las respuestas.

**URL de la página:** https://gamudel.github.io/aa3-examen-p3-equipo-1/latidos/

| Problema | Cuaderno | Lo que eligieron |
|---|---|---|
| 1 · CardioRitmo Wearable | `ecg/problema1_ecg.ipynb` | **Optuna #11**: Conv1D de 2 bloques, 8 filtros, kernel 7, **993 parámetros** (13.1 veces menos que el intento 0). En la prueba: sensibilidad 0.9856, especificidad 0.9949, AUC 0.9984. Al celular va la versión **float32** (21.8 KB, 0.029 ms por latido). |
| 2 · TrasladoSeguro | `taxi/problema2_taxi.ipynb` | **Q-learning con 5,000 episodios**: con lluvia entrega el 100 % de los pacientes, 0 maniobras ilegales y 15.82 pasos en promedio (12.6 sin lluvia). |

## Estructura

```
├── ecg/    problema1_ecg.ipynb, resultados_ecg.csv, optuna_ecg.csv, captura_celular.png, modelo/ (3 ONNX)
├── taxi/   problema2_taxi.ipynb, resultados_taxi.csv, modelo/ (q_qlearning.npy, q_sarsa.npy)
└── docs/   la página (GitHub Pages desde /docs); latidos/ con los dos ONNX, config.json y latidos.json
```

**Nota sobre el Taxi en Colab:** gymnasium 1.3 o más nueva ya no trae `Taxi-v3`. El cuaderno agrega, antes de la celda de partida (que no cambia), una celda que instala gymnasium 1.2.3 si hace falta.
