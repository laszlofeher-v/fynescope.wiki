# Web Server & Voice Control

When compiled with the `web` build tag, `fynescope` can stream a live view of the GUI to any web browser on the network using MJPEG. It also includes an integrated **Voice Control** interface powered by the Web Speech API, allowing hands-free operation of basic oscilloscope functions!

## Starting the Server

To enable the web server, start the application with the `-webport` flag:
```bash
./fynescope -demo -webport=8080
```

You can secure the web server using HTTP Basic Authentication by providing the `-webauth` and `-webauth-view` flags:
```bash
./fynescope -demo -webport=8080 -webauth=admin:secret -webauth-view=guest:hello
```

When authentication is enabled, logging in with the `-webauth` credentials grants full access (including voice control), while the `-webauth-view` credentials grant read-only access to the stream.

If you want to start a secondary port that strictly serves the stream without the voice control interface, use `-webport-novoice=8081`.

Then open `https://localhost:8080` (or `https://<host>:8080` over the network) in a modern web browser.

## Important Notes

> [!WARNING]
> **HTTPS & Self-Signed Certs:** To securely access the microphone, modern browsers require HTTPS. The Fynescope server generates a self-signed TLS certificate automatically on startup. Your browser will display a "Your connection is not private" warning; you must click "Advanced -> Proceed to site" to access it.

> [!TIP]
> **Web Stream on Linux (X11):** Because Fynescope captures the screen via OpenGL `glReadPixels`, placing the application in a background workspace or completely obscuring it might result in the underlying OS discarding its frame buffer. If you view the web stream from another workspace on the same machine, it may capture your current active screen instead (e.g., your browser), creating an infinite "hall of mirrors" effect. Keep the Fynescope window on the same workspace, or run it headlessly using a virtual framebuffer (e.g., `xvfb-run ./fynescope -webport=8080`).

## Voice Control Features

Click "Start Voice Control" in the web UI. You can say commands like:
- *"Run"*
- *"Stop"*
- *"Enable Channel A"*
- *"AC channel A"*
- *"Invert channel B"*
- *"Rising channel A"* (for edge trigger direction)
- *"Trigger channel A"* (sets primary trigger source)

### Customizing Voice Commands

Voice commands are dynamically loaded from YAML files located in the `voice_commands/` directory. You can edit these YAML files or create new ones to add custom voice trigger phrases for actions like running, stopping, toggling channels, AC/DC coupling, inversion and trigger edge settings.
