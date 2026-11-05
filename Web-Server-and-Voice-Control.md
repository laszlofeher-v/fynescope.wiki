# Web Server & Voice Control

When compiled with the opt-in `web` build tag (`go build -tags=web`), `fynescope` can stream a live, real-time video feed of the oscilloscope interface to any web browser on your local network using MJPEG. It also features an integrated **Voice Control** interface powered by the browser's Web Speech API for hands-free operation in lab environments.

> [!NOTE]
> Looking for programmatic control or data extraction via REST? See the [Remote API](Remote-API) page for documentation on the HTTPS REST API server (`-apiport`).

---

## Starting the Web Server

Start the application with the `-webport` flag to launch the live web interface:

```bash
./fynescope -demo -webport=8080
```

### Authentication (Basic Auth)
You can protect the web server using HTTP Basic Authentication:
```bash
./fynescope -demo -webport=8080 -webauth=admin:secret -webauth-view=guest:hello
```

- **Full Access (`-webauth`)**: Logging in with these credentials grants interactive access, including the speech recognition voice control microphone interface.
- **Read-Only Stream (`-webauth-view`)**: Users logging in with these credentials can view the live MJPEG display stream but cannot issue voice commands.

### Stream-Only Port (`-webport-novoice`)
If you want to expose a dedicated secondary port that strictly serves the visual video stream without loading the voice control JavaScript client, use `-webport-novoice`:
```bash
./fynescope -webport=8080 -webport-novoice=8081
```

Once started, open `https://localhost:8080` (or `https://<host-ip>:8080`) in a modern browser (Chrome, Edge, Firefox, or Safari).

---

## Important Security & Environment Notes

> [!WARNING]
> **HTTPS & Self-Signed TLS Certificates:**
> Browsers strictly require a secure HTTPS connection to grant microphone access for the Web Speech API. Fynescope automatically creates an in-memory self-signed TLS certificate on startup. When connecting for the first time, your browser will display a certificate warning (e.g., *"Your connection is not private"*). Click **Advanced → Proceed to site** to access the application.

> [!TIP]
> **X11 / Linux Screen Buffers:**
> Fynescope captures screen frames directly via OpenGL (`glReadPixels`). On Linux with X11, placing the application in an inactive workspace or completely minimizing it may cause the display server to suspend frame buffer rendering. To ensure a continuous stream:
> - Keep Fynescope visible on an active monitor, or
> - Run Fynescope headlessly using a virtual framebuffer:
>   ```bash
>   xvfb-run ./fynescope -webport=8080
>   ```

---

## Hands-Free Voice Control

Click **Start Voice Control** in the web interface to activate speech recognition. You can speak common lab commands naturally:

- *"Run"* / *"Start"* — Resumes continuous signal acquisition.
- *"Stop"* / *"Halt"* — Freezes the current acquisition buffer.
- *"Single"* — Arms single-shot trigger mode.
- *"Enable Channel A"* / *"Disable Channel B"* — Toggles channel visibility.
- *"AC Channel A"* / *"DC Channel A"* — Changes input coupling.
- *"Invert Channel B"* — Inverts vertical polarity.
- *"Rising Channel A"* / *"Falling Channel A"* — Changes edge trigger direction.
- *"Trigger Channel A"* — Assigns the primary trigger source.

### Customizing Voice Commands
Voice commands and keyword mappings are loaded dynamically from YAML files located in the `voice_commands/` directory. You can edit these YAML files or create new domain-specific phrase dictionaries to customize trigger words, synonyms, and localized terms.
