# Truverion ID Document Liveness Detection SDK

**Linux developer demo for document presentation integrity.** Check an ID image for signs of screen replay, portrait replacement, or a printed copy. Streamlit and FastAPI use the same native SDK adapter.

[⬇️ Download Linux SDK engine](https://drive.google.com/file/d/1AeoifTRfU9Ax-q3ixFk3vIlHyboJEHb_/view?usp=sharing) · [📚 Developer documentation](https://docs.truverion.tech) · [✉️ SDK and licensing support](mailto:contact@truverion.tech)

[Quick start](#quick-start) · [API reference](#api-reference)

## Demo options

| Demo | Use it to | Local address |
| :--- | :--- | :--- |
| 🖥️ **Streamlit** | Upload or capture an ID image and review the decision, integrity scores, and raw SDK response. | [localhost:8501](http://localhost:8501) by default |
| 🔌 **FastAPI + Postman** | Submit an ID image as a file or Base64 JSON and inspect the response. | [localhost:9000/docs](http://localhost:9000/docs) |

## Quick start

Clone the public demo repository and enter the project directory:

```bash
git clone https://github.com/Truverion/Truverion-ID-Document-Liveness-Detection-Demo.git
cd Truverion-ID-Document-Liveness-Detection-Demo
```

1. On Ubuntu 22.04 or later, [download the ID Document Liveness Detection SDK engine](https://drive.google.com/file/d/1AeoifTRfU9Ax-q3ixFk3vIlHyboJEHb_/view?usp=sharing) and put `engine/` and the matching `dependency/` files in the project root.
2. [Install the runtime and configure the license](#install-on-ubuntu).
3. Choose a demo from the project root. To run both, start them in separate terminals.

   ```bash
   ./run_all.sh -s  # Streamlit
   ./run_all.sh -f  # FastAPI
   ```

## Install on Ubuntu

The SDK recommends 8 CPU cores, 8 GB RAM, and 8 GB storage. Use the [SDK engine archive](https://drive.google.com/file/d/1AeoifTRfU9Ax-q3ixFk3vIlHyboJEHb_/view?usp=sharing) for your Linux system and architecture. Check that `engine/header.py`, `engine/model/`, and the matching native libraries in `dependency/` are available.

```bash
chmod +x install.sh run_all.sh
./install.sh
```

The installer installs system and Python dependencies, copies the native libraries into `/usr/lib`, and refreshes the library cache. Before launch, set `LICENSE_KEY` or place your authorized offline `license.txt` in the project root.

Streamlit uses port 8501 when available and tries the next free port through 8600. Open the URL printed by the launcher. Set `STREAMLIT_PORT=8510` to request a specific port.

## Demo walkthrough

### Streamlit · Select a document

Upload or capture an ID image. If you add sample JPGs to `examples/`, you can also select one from the sample gallery.

![Streamlit document input with upload, camera, and sample gallery controls](assets/streamlit-document-input.webp)

### Streamlit · Review the liveness result

Review the decision and the three integrity scores. In the screenshot, screen replay and printed-copy integrity are below the configured threshold of **0.50**, producing a potential-spoof decision. Expand the technical response to inspect the raw SDK JSON.

![Streamlit document liveness result with three integrity scores](assets/streamlit-liveness-results.webp)

### FastAPI · Test in Postman

The screenshot uses the compatible `POST /process_image` endpoint. In **Body → form-data**, add an `image` field of type **File**. The response shows the decision, threshold, three integrity scores, and raw SDK output.

![Postman multipart document liveness request and JSON response](assets/postman-document-liveness.webp)

## API reference

| Method and route | Input or purpose |
| :--- | :--- |
| `POST /api/v1/check` | Multipart `image` file. PNG, JPEG, WebP, BMP, and TIFF up to 15 MB. |
| `POST /process_image` | Compatible multipart endpoint with the same response schema. |
| `POST /process_image_base64` | JSON with a `base64` image, including data URIs. |
| `GET /health` | Check SDK readiness. |

```bash
curl --request POST http://localhost:9000/api/v1/check \
  --form 'image=@document.jpg'
```

The SDK returns `spoof` when any integrity score falls below the threshold. Set `ID_LIVENESS_THRESHOLD` to change the default of `0.5`. Image EXIF orientation is corrected before processing.

## Native runtime and troubleshooting

Streamlit reuses a persistent isolated worker after the initial SDK load. The UI reports native processing time separately from initialization. Worker crashes are isolated from Streamlit, and a subsequent request can restart the worker.

The worker defaults to a maximum image side of 2048 pixels. Use `ID_LIVENESS_MAX_SIDE` to adjust it, or set it to `0` to use the original resolution. If a worker prints `Killed`, check available memory with `free -h` and review kernel OOM messages. The license, engine, models, and native dependencies are required to run inference.

[Truverion website](https://truverion.tech)
