<div align="center">
  
  <img src="https://raw.githubusercontent.com/lemonunblocked/LemonUnblocked/refs/heads/main/public/lemon-text-logo-white.png" width="644" />
  <hr />
  LemonUnblocked is a web browser for proxying requests & entertainment.
  
  <br />
  <br />
  <img width="1278" height="628" alt="preview" src="https://raw.githubusercontent.com/lemonunblocked/LemonUnblocked/refs/heads/main/public/preview.png" />
</div>

## Overview
LemonUnblocked is a browser-in-browser style web proxy that lets you route requests through a built-in proxy engine, built with [React](https://github.com/facebook/react).

> [!IMPORTANT]
> Please consider starring the repository if you are forking it!

### List of features:
| Feature | Implemented |
|---------|-------------|
| Web Proxy | Yes |
| Browser-like UI | Yes |
| Cloak Features | Yes |
| Quick Links | Yes |
| Search Engine Switcher | Yes |
| Themes/Site Customization | Yes |
| Multiple Backends (Scramjet/UV) | Yes |
| Multiple Transports (Libcurl/Epoxy/Bare-Mux) | Yes |

---

### Development & Building
#### Production:
```bash
git clone https://github.com/lemonunblocked/lemon.git
cd lemon
npm i
npm run build
node server.js
```

#### Development:
```bash
git clone https://github.com/lemonunblocked/lemon.git
cd lemon
npm i
npm run dev
```

---

### Free static hosting with chat
If you want to host the frontend on a free static host such as Tiiny Host, build in static mode so the app uses hash routes:

```bash
STATIC=true npm run build
```

For chat, you now have two free-hosting options:

1. Separate backend:
Set `VITE_LEMON_CHAT_API_BASE` to a public backend that serves `/api/lemon-chat/messages`.

2. Fully static chat with Supabase:
- Create a free Supabase project.
- Run [supabase/lemon-chat.sql](supabase/lemon-chat.sql) in the SQL editor.
- Create a `.env` file from [copy.env](copy.env) and set:

```bash
STATIC=true
VITE_LEMON_CHAT_SUPABASE_URL="https://your-project.supabase.co"
VITE_LEMON_CHAT_SUPABASE_ANON_KEY="your-anon-key"
```

Then rebuild and upload the `dist` folder to your static host. On Tiiny Host, use the static build and open routes like `/#/chat`.

---

> [!NOTE]
> This project uses the Wisp protocol for proxying. You can host your own endpoint with [lemonunblocked/wisp-server](https://github.com/lemonunblocked/wisp-server) and configure LemonUnblocked to use it.

---

### Contributors / Developers
| Name | Role | GitHub |
|------|------|--------|
| LemonUnblocked | Lead Developer | [@lemonunblocked](https://github.com/lemonunblocked) |
| Derpman | Original Creator | [@qerionx](https://github.com/qerionx) |

> [!NOTE]
> Want to be on this list? Make a few pull requests!

---

### Made possible thanks to:
* [MercuryWorkshop/wisp-server-node](https://github.com/MercuryWorkshop/wisp-server-node)
* [MercuryWorkshop/scramjet](https://github.com/MercuryWorkshop/scramjet)
* [MercuryWorkshop/epoxy-transport](https://github.com/MercuryWorkshop/epoxy-transport)
* [MercuryWorkshop/libcurl-transport](https://github.com/MercuryWorkshop/libcurl-transport)
* [mercuryworkshop/bare-mux](https://github.com/MercuryWorkshop/bare-mux)
* [titaniumnetwork-dev/Ultraviolet](https://github.com/titaniumnetwork-dev/Ultraviolet)
* [lucide-icons/lucide](https://github.com/lucide-icons/lucide)
* [pmndrs/zustand](https://github.com/pmndrs/zustand)
* [Stuk/jszip](https://github.com/Stuk/jszip)

## License
This project is licensed under the **GNU Affero GPL v3 (AGPL-3.0)**.  
See the [LICENSE](LICENSE) file for more details.
