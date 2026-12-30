# HuntersTierlist · endpoint

🇪🇸 [Español](#español) · 🇬🇧 [English](#english)

---

## Español

### ¿Qué es este repositorio?

Este repositorio contiene **un solo archivo de configuración**: [`endpoint.json`](./endpoint.json).

Los mods de **HuntersTierlist** lo leen para saber en qué dirección está la API en ese momento. Es un "directorio" público: en vez de dejar la dirección escrita dentro del mod (y tener que recompilarlo y volver a publicarlo cada vez que cambie), el mod consulta este archivo.

Si llegaste aquí revisando el tráfico de un mod o siguiendo una URL que viste en una petición: **es esto, y nada más**. Puedes comprobarlo tú mismo.

### Qué contiene `endpoint.json`

```json
{
  "schema": 1,
  "status": "online",
  "web": "https://hunterstiers.com",
  "api": "https://hunterstiers.com/api/v1",
  "updated": "2026-11-29T12:00:00+00:00"
}
```

| Campo | Significado |
|---|---|
| `schema` | Versión del formato del archivo. |
| `status` | Estado informativo del servicio. |
| `web` | Dirección de la web pública. |
| `api` | Dirección base de la API que consultan los mods. |
| `updated` | Fecha de la última actualización. |

### Qué NO hay aquí

- ❌ No hay código ejecutable, scripts ni binarios.
- ❌ No hay contraseñas, tokens ni claves.
- ❌ No hay datos de jugadores ni de usuarios.
- ❌ El archivo no ejecuta nada: es texto plano con direcciones.

Todo el historial de cambios es público (pestaña **Commits**), así que puedes ver cada vez que se modificó y qué cambió.

### Por qué existe

La web y la API de HuntersTierlist estuvieron antes detrás de direcciones temporales que cambiaban en cada reinicio. Este archivo permitía que los mods siguieran funcionando sin actualizarlos. Ahora la web tiene dominio propio (`hunterstiers.com`), pero se mantiene el archivo para que, si la dirección cambia en el futuro, los mods ya instalados no dejen de funcionar.

### Cómo comprobarlo tú mismo

1. Abre [`endpoint.json`](./endpoint.json): es texto, léelo.
2. Revisa el historial de commits: solo debe haber cambios en las direcciones y la fecha.
3. Visita la web indicada en `web` y compara con lo que dicen los mods.

### Contacto

¿Dudas, o algo te parece raro? Escríbenos y lo explicamos: **[[4046458](https://canary.discord.com/users/806322592738574357) / [En el servidor de Discord](https://discord.gg/r89uCjTMmd)]**.

---

## English

### What is this repository?

This repository contains **a single configuration file**: [`endpoint.json`](./endpoint.json).

The **HuntersTierlist** mods read it to find out where the API is located at any given moment. Instead of hard-coding the address inside the mod (and having to rebuild and republish it every time it changes), the mod checks this file.

If you ended up here while inspecting a mod's network traffic or following a URL from a request: **this is all it is.** You can verify it yourself.

### What `endpoint.json` contains

```json
{
  "schema": 1,
  "status": "online",
  "web": "https://hunterstiers.com",
  "api": "https://hunterstiers.com/api/v1",
  "updated": "2026-11-29T12:00:00+00:00"
}
```

| Field | Meaning |
|---|---|
| `schema` | File format version. |
| `status` | Informational service status. |
| `web` | Public website address. |
| `api` | Base address of the API the mods query. |
| `updated` | Date of the last update. |

### What is NOT here

- ❌ No executable code, scripts or binaries.
- ❌ No passwords, tokens or keys.
- ❌ No player or user data.
- ❌ The file doesn't run anything: it is plain text with addresses.

The full change history is public (**Commits** tab), so you can see every time the file was modified and what changed.

### Why it exists

The HuntersTierlist website and API used to sit behind temporary addresses that changed on every restart. This file let the mods keep working without being updated. The site now has its own domain (`hunterstiers.com`), but the file stays so that, if the address ever changes again, already-installed mods keep working.

### How to verify it yourself

1. Open [`endpoint.json`](./endpoint.json): it's plain text, read it.
2. Check the commit history: it should only show changes to the addresses and the date.
3. Visit the site listed in `web` and compare it with what the mods say.

### Contact

Questions, or something looks off? Reach out and we'll explain: **[[4046458](https://canary.discord.com/users/806322592738574357) / [On Discord Server](https://discord.gg/r89uCjTMmd)]**.
