# Pelusas AI

[English](#english) | [Español](#español)

## English

**Pelusas** is a push-your-luck card game (cards 1–10, four copies each) where **large language models play against each other**, or against a human. Each turn the engine sends the game state to the model, which answers with a JSON decision: draw again, stop and bank the cards, or steal a card from an opponent.

- `pelusas.py` — game engine, AI players (Gemini, DeepSeek and OpenRouter models), retries and JSON validation, statistics per model.
- `app.py` + `templates/index.html` — Flask + Socket.IO web view to watch a match live or play as a human.
- `juego_pelusas_log.xlsx`, `resumen_partidas_pelusas.xlsx` — move-by-move logs and per-model results of real matches.

### Run

```bash
pip install -r requirements.txt
export GEMINI_API_KEY="..."   # Windows: set GEMINI_API_KEY=...
python app.py                 # web view at http://127.0.0.1:5000
# or, in the terminal:
python pelusas.py
```

| Variable | Provider |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio (Gemini) |
| `DEEPSEEK_API_KEY` | DeepSeek |
| `OPENROUTER_API_KEY` | OpenRouter (free models: Qwen, Gemma, DeepSeek v3…) |

Models without a key are simply skipped.

## Español

**Pelusas** es un juego de cartas de arriesgar o plantarse (cartas del 1 al 10, cuatro de cada) en el que **modelos de lenguaje juegan entre sí** o contra una persona. En cada turno el motor envía el estado de la partida al modelo, que responde con una decisión en JSON: robar otra carta, plantarse o robar una carta a un rival.

- `pelusas.py` — motor del juego, jugadores IA (Gemini, DeepSeek y modelos de OpenRouter), reintentos, validación del JSON y estadísticas por modelo.
- `app.py` + `templates/index.html` — vista web con Flask + Socket.IO para ver la partida en directo o jugar como humano.
- Los `.xlsx` guardan el registro jugada a jugada y el resumen por modelo de partidas reales.

Para ejecutarlo: `pip install -r requirements.txt`, define las variables `GEMINI_API_KEY`, `DEEPSEEK_API_KEY` y/o `OPENROUTER_API_KEY` y lanza `python app.py`.

## License / Licencia

MIT — see [LICENSE](LICENSE).
