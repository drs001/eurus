```markdown
# Eurus

> Ligue e desligue seu PC pela rede local, deitado na cama.

App iOS (Objective-C) + servidor FastAPI + dashboard web para controle remoto via Wake-on-LAN e HTTP.

---

## Stack

- **iOS** — Objective-C, compilado com Theos
- **Server** — Python 3.10+, FastAPI, WebSocket
- **Dashboard** — HTML/CSS/JS puro

---

## Estrutura

```
eurus/
├── server/          # FastAPI + dashboard
├── ios/             # app Objective-C (Theos)
├── scripts/off.bat  # shutdown /s /f /t 5
└── release/Eurus.ipa
```

---

## Rodando

**1. Servidor**

```bash
cd server
pip install -r requirements.txt
export EURUS_TOKEN="$(python -c 'import secrets;print(secrets.token_urlsafe(48))')"
export EURUS_WEATHER_KEY="sua_chave_weatherapi"
python main.py
```

Dashboard em `http://SEU_IP:8080/dashboard/`.

**2. Wake-on-LAN**

Ative `Wake on Magic Packet` na placa de rede (Windows + BIOS) e reserve um IP fixo no roteador.

**3. App iOS**

Baixe [`Eurus.ipa`](../../releases/latest) e instale via AltStore, Sideloadly ou TrollStore.

> IPA não assinada — precisa de sideload.

---

## Configuração do app

Toque em **+** e cadastre:

| Campo | Exemplo |
|---|---|
| Nome | `Meu PC` |
| MAC | `AA:BB:CC:DD:EE:FF` |
| IP WOL | `192.168.2.168` |
| Máscara | `255.255.255.0` |
| IP Servidor | `192.168.2.106` |
| Token | `seu_token` |

---

## API

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/shutdown?token=...` | Desliga o PC |
| `GET` | `/stats` | CPU / RAM / disco |
| `GET` | `/weather` | Clima atual |
| `WS` | `/ws` | Stats em tempo real |

---

## Segurança

Feito para **rede local confiável**. Não exponha a porta `8080` publicamente. Use token longo e restrinja por IP em `config.py`.

---

## Licença

MIT

```
