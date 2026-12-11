[README.md](https://github.com/user-attachments/files/36209455/README.md)
<p align="center">
  <img src="composithor-logo.png" alt="Logo de ComposiThor" width="160">
</p>

<h1 align="center">ComposiThor</h1>

<p align="center">
  Estudio de composición musical en el navegador: escribe notas en un pentagrama, mezcla varias pistas,
  crea canciones completas con inteligencia artificial y expórtalas a MP3.
  <br>
  <b>Un solo archivo HTML · sin instalación · sin servidor</b>
</p>

<p align="center">
  <a href="https://federicopantalone.github.io/composithor/"><b>▶ Abrir la app</b></a>
</p>

---

## ✨ Qué puedes hacer

- **Componer en un pentagrama**: haz clic para poner y quitar notas, de Do3 a Do6, con redondas, blancas, negras, corcheas y semicorcheas.
- **Varias pistas a la vez**, cada una con su instrumento, color, volumen, silencio (mute) y solo.
- **31 instrumentos sintetizados** en tiempo real: piano, piano eléctrico, órgano, guitarra, bajo, arpa, violín, chelo, contrabajo, cuerdas, banjo, mandolina, flauta, clarinete, saxofón, oboe, trompeta, trombón, tuba, xilófono, campanas, coro, sintetizador, pad, handpan, kalimba, acordeón, armónica, theremin, tambor de acero y **batería**.
- **Tocar con el teclado** del ordenador o con el ratón: las notas suenan mientras mantienes la tecla.
- **Automatización de volumen**: dibuja curvas con subidas, bajadas, crescendos y fades para cada pista.
- **Crear canciones con IA**: describe un estilo ("balada triste en Re menor con piano y chelo") y la IA compone una canción completa de 1 a 6 minutos, con varias pistas, secciones y dinámica.
- **Importar canciones desde texto** con un formato muy sencillo (ver más abajo).
- **Exportar a MP3** con la misma mezcla que oyes en la app.
- **Deshacer**, repetir en bucle, cambiar el tempo y guardado automático en el navegador.

## 🎧 Sonido

Todo el audio se genera en el navegador con la Web Audio API, sin muestras grabadas:

- Mezcla por instrumento: corte de graves, reverb y eco estéreo sincronizado con el tempo.
- Reverb de sala con reflexiones tempranas y una cola natural.
- Ecualizador, compresor y limitador en la salida para que suene lleno y sin saturar.
- Interpretación "humana": acentos según el compás, acordes equilibrados, rasgueo en guitarra, arpa y piano, y pequeñas variaciones de tiempo y fuerza.
- Bajo y contrabajo suenan una octava por debajo de lo escrito, como los instrumentos reales.

## 🤖 Inteligencias artificiales compatibles

Elige la IA que prefieras y pon su clave API. Cada una guarda su propia clave y la app carga automáticamente la lista de modelos disponibles.

| IA | Dónde conseguir la clave | Notas |
|---|---|---|
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | Una sola clave para casi todos los modelos |
| Google Gemini | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | Tiene uso gratuito |
| ChatGPT (OpenAI) | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) | Clave de la plataforma de OpenAI |
| Claude (Anthropic) | [console.anthropic.com](https://console.anthropic.com/settings/keys) | Clave de la consola de Anthropic |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com/api_keys) | Muy económica |
| Mistral | [console.mistral.ai](https://console.mistral.ai/api-keys) | Tiene plan gratuito |
| Groq | [console.groq.com/keys](https://console.groq.com/keys) | Gratis y muy rápida |
| Grok (xAI) | [console.x.ai](https://console.x.ai) | |

> **Nota:** las suscripciones de ChatGPT Plus o Claude Pro no incluyen clave API; hace falta una clave de la plataforma para desarrolladores de cada empresa.
> Si alguna IA no permite conexiones directas desde una página web, usa OpenRouter: da acceso a los mismos modelos.

Si un modelo falla o la canción no tiene la duración pedida, la app se lo indica a la IA para que la corrija o prueba con el siguiente modelo.

## 🔒 Privacidad

- ComposiThor no tiene servidor: todo funciona en tu navegador.
- Tus claves API **no están en el código**. Se guardan solo en tu navegador (si dejas marcada la casilla) y se envían únicamente a la IA que elijas.
- Tus canciones también se guardan solo en tu navegador.

## 📝 Formato de texto para canciones

Puedes escribir o pegar canciones con el botón **Texto**. Es el mismo formato que usa la IA.

```text
tempo: 96

pista: Piano
volumen: 80
seccion A
La4:1 Do5:0.5 Mi5:0.5 Re5:2
Do5:2 _:2
seccion B
Mi5:1 Sol5:1 La5:2
Sol5:4
repite A
repite B x2
volumen 0:60 16:100 40:0

pista: Bajo
seccion A
La3:2 Mi3:2
Fa3:4
seccion B
Do3:2 Sol3:2
Sol3:4
repite A
repite B x2
```

| Escribe | Significa |
|---|---|
| `tempo: 96` | Velocidad en pulsos por minuto |
| `pista: Guitarra` | Empieza una pista con ese instrumento |
| `Do4:1 Re4:0.5` | Notas seguidas: nota y duración en negras (4 redonda, 2 blanca, 1 negra, 0.5 corchea, 0.25 semicorchea) |
| `Do4+Mi4+Sol4:4` | Acorde (varias notas a la vez) |
| `_:1` | Silencio de una negra |
| `Sol4 2 8` | Nota, duración y momento de inicio (en negras) |
| `Fa#4`, `Sib4` | Sostenidos con `#` y bemoles con `b` |
| `C4`, `D4`, `E4`… | También valen los nombres en inglés |
| `seccion A` / `repite A x2` | Define una parte y la repite sin volver a escribirla |
| `volumen: 80` | Volumen base de la pista (0 a 100) |
| `volumen 0:100 32:50 64:100` | Curva de volumen: `negra:porcentaje` |
| `# comentario` | Línea ignorada |

### Batería

En una `pista: Batería` cada nota es un golpe (la octava no importa, salvo en los toms):

| Nota | Golpe |
|---|---|
| Do | Bombo |
| Re | Caja |
| Re# | Aro |
| Mi | Palmas |
| Fa | Charles cerrado |
| Sol | Charles abierto |
| La | Tom (más agudo cuanto más alto) |
| Si | Platillo |

```text
pista: Batería
Do4+Fa4:0.5 Fa4:0.5 Re4+Fa4:0.5 Fa4:0.5 Do4+Fa4:0.5 Do4+Fa4:0.5 Re4+Fa4:0.5 Fa4:0.5
```

## 🚀 Usarla o publicarla

**En tu ordenador:** descarga `index.html` y ábrelo con cualquier navegador moderno (Chrome, Edge, Firefox o Safari).

**En GitHub Pages:**

1. Sube `index.html` (y `composithor-logo.png` si quieres el logo en este README) a un repositorio público.
2. Ve a **Settings → Pages**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guarda.
3. En un par de minutos la app estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.

## 🛠️ Tecnología

- HTML, CSS y JavaScript puro, en un único archivo.
- [Web Audio API](https://developer.mozilla.org/es/docs/Web/API/Web_Audio_API) para la síntesis y la mezcla.
- [lamejs](https://github.com/zhuker/lamejs) (incluido en el archivo) para codificar MP3.
- `localStorage` para guardar canciones y ajustes en el navegador.
