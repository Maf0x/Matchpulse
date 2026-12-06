# MATCHPULSE

Aplicación de fútbol con datos reales de [API-Football](https://www.api-football.com/): partidos en directo, resultados, estadísticas, alineaciones, clasificaciones y equipos favoritos.

**Abrir la app:** https://maf0x.github.io/Matchpulse/

---

## Añadirla a la pantalla de inicio (iPhone)

1. Abre https://maf0x.github.io/Matchpulse/ en **Safari** (no en Chrome ni dentro de otra app).
2. Toca el botón **Compartir** (el cuadrado con la flecha hacia arriba).
3. Desliza hacia abajo y toca **Añadir a pantalla de inicio**.
4. Deja el nombre **MATCHPULSE** y toca **Añadir**.

La app instalada guarda sus datos por separado de Safari. Configura la clave o el proxy y tus favoritos dentro de la app instalada.

---

## Poner tu API

Necesitas una cuenta en [API-Football](https://www.api-football.com/) y copiar tu **API Key** desde tu panel (mantén pulsado el texto y toca **Copiar**).

En MATCHPULSE toca el **engranaje** (arriba a la derecha) para abrir **Ajustes**.

### Opción A: clave directa

1. En **Modo**, elige **Directa**.
2. Mantén pulsado el campo **Clave API-FOOTBALL** y toca **Pegar**.
3. Toca **Guardar**.
4. Toca **Probar conexión**. Debe aparecer "Conexión correcta".

La clave se guarda solo mientras la app está abierta. Al cerrarla tendrás que pegarla otra vez.

### Opción B: proxy

Un proxy es un servidor tuyo que añade la clave a cada consulta, así tu clave no queda en el teléfono. Debes crear el tuyo; la app no incluye ninguno.

**1.** En [Cloudflare Workers](https://workers.cloudflare.com/) crea un Worker nuevo y pega este código:

```js
export default {
  async fetch(request, env) {
    const cors = {
      "Access-Control-Allow-Origin": "https://maf0x.github.io",
      "Access-Control-Allow-Methods": "GET, OPTIONS",
      "Access-Control-Allow-Headers": "*"
    };

    if (request.method === "OPTIONS") return new Response(null, { headers: cors });
    if (request.method !== "GET") return new Response("Método no permitido", { status: 405, headers: cors });

    const url = new URL(request.url);
    const permitidas = [
      "/status", "/fixtures", "/fixtures/statistics", "/fixtures/events",
      "/fixtures/lineups", "/standings", "/leagues", "/teams"
    ];
    if (!permitidas.includes(url.pathname)) {
      return new Response("Ruta no permitida", { status: 404, headers: cors });
    }

    const r = await fetch("https://v3.football.api-sports.io" + url.pathname + url.search, {
      headers: { "x-apisports-key": env.API_KEY }
    });
    return new Response(r.body, {
      status: r.status,
      headers: { ...cors, "Content-Type": "application/json" }
    });
  }
};
```

**2.** En el Worker ve a **Settings → Variables and Secrets**, crea un **Secret** llamado `API_KEY`, pega tu clave de API-Football y despliega.

**3.** Copia la dirección del Worker (termina en `.workers.dev`, empieza con `https://` y no lleva barra final).

**4.** En MATCHPULSE, **Ajustes**:

1. En **Modo**, elige **Proxy seguro**.
2. Mantén pulsado el campo **URL del proxy** y toca **Pegar**.
3. Toca **Guardar** y luego **Probar conexión**.
