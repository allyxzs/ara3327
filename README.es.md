# Formas geométricas · Constructor visual · ARA 3327

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Construye polígonos visualmente: perímetro, área, copias y diagonal a cualquier escala.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Construye polígonos visualmente: perímetro, área, copias y diagonal a cualquier escala. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Duplicar el lado cuadruplica el área: escala con respeto.
- El perímetro crece en línea, el área en cuadrado.
- El margen cubre corte, espaciado y un error honesto.
- Dibújalo una vez en papel cuadriculado; el ojo aprende más rápido que la fórmula.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33270> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Lado / radio** = `5.0`
- **Copias a construir** = `4.0`
- **Escala (%)** = `100.0`
- **Margen (%)** = `10.0`

Salidas:

- **Perímetro (uno)**: `31.42`
- **Área (uno)**: `78.54`
- **Área total con margen**: `345.57`
- **Diagonal**: `7.07`

```console
$ ./bin/ara3327 demo
Geometry Shapes Visual Builder
{"agent": "ara3327", "name": "Geometry Shapes Visual Builder", "inputs": [5.0, 4.0, 100.0, 10.0], "result": [31.42, 78.54, 345.57, 7.07]}
$ ./bin/ara3327 calculate 5.0 4.0 100.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3327","port":33270}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
