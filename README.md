# PersianDating ♥

**Live chat for Persian speakers worldwide** — no sign-up, no accounts, no database. Pick a nickname, choose a room, and start talking with Farsi/Dari speakers from Tehran to Houston, Toronto to Dubai.

**▶ Try it live:** https://rahimi655.github.io/PersianDating/

## How it works

PersianDating is a single static page (GitHub Pages) that connects your browser directly to a public MQTT broker over secure WebSockets (`wss://broker.hivemq.com:8884/mqtt`). Each chat room is an MQTT topic (`persiandating/rooms/<room>`); messages are published to the topic and delivered instantly to everyone in the room, anywhere in the world.

- **No server to run** — the broker relays messages; nothing is stored.
- **No accounts** — a nickname is all you need. Messages are ephemeral: close the tab and they're gone.
- **Rooms by city** — Global, Tehran, Houston, Los Angeles, Toronto, London, Dubai, Kabul, Dushanbe.
- **Persian-first UI** — full RTL interface with Persian timestamps.

## Safety

- **18+ only.**
- Rooms are **public**: anyone in the room can read messages. Never share phone numbers, addresses, banking details, or passwords.
- Be respectful. Harassment and inappropriate content are not welcome.
- Because messages are not stored, there is no history and no moderation log — treat it like a public café conversation.

## Run it yourself

It's one file. Clone the repo and open `index.html`, or serve it with any static host:

```bash
git clone https://github.com/rahimi655/PersianDating.git
cd PersianDating
python3 -m http.server 8000   # then open http://localhost:8000
```

To use your own MQTT broker, change the `mqtt.connect(...)` URL in `index.html`.

## Roadmap

- Private 1-to-1 chats (per-user topics)
- Presence count per room
- Optional profiles with photos (requires a backend)
- Moderation tools

## License

[MIT](LICENSE) — maintained by [Abdul Ghafor Rahimi](https://github.com/rahimi655), Houston, Texas.
