<img src="assets/truverion-logo.svg" alt="Truverion" width="240">

# ID Document Liveness Detection for Linux

Assess an image of an identity document and review the liveness result.

[GitBook guide](https://docs.truverion.tech/id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application) · [Requirements](#requirements) · [Setup](#setup) · [Sample application](#sample-application) · [Contact & Support](#contact--support)

## Download the demo

[Truverion-ID-Document-Liveness-Detection-Demo.zip](https://drive.google.com/file/d/10QSh2h9P1b0Eio_-DMZXl0hrYWeax4_M/view?usp=sharing)

## Features

- Streamlit interface for trying the workflow with sample inputs.
- FastAPI service with interactive documentation and a health endpoint.
- Native SDK setup and hardware ID lookup for offline licensing.

## Requirements

- Ubuntu 22.04, sudo access for installation, and network access for system and Python packages.
- Matching native SDK files and a license valid for the target machine.

## Setup

### Add the native SDK

Extract the demo ZIP. From the extracted project folder, add the matching `engine/` and `dependency/` directories. Keep `engine/header.py` and the supplied `engine/model/` files together. Add the matching native SDK libraries to `dependency/`.

### Install and activate

```bash
chmod +x install.sh run_all.sh
./install.sh
./run_all.sh --hwid
```

Run the installer as your regular user with sudo available. It creates a project-local `.venv`. Create that environment on the destination device if you move the demo to a new machine.

Use the hardware ID to request an offline license, then save the issued `license.txt` beside `run_all.sh`. For online activation, set `LICENSE_KEY` in the launch terminal. `-h` is also accepted.

## Sample application

| Mode | Command | Open locally |
| --- | --- | --- |
| Streamlit | `./run_all.sh -s` | Use the URL printed by the launcher, starting at port 8501. |
| FastAPI | `./run_all.sh -f` | [localhost:9000/docs](http://127.0.0.1:9000/docs) |

Use separate terminals to run both services. The entry points are `streamlit/app.py` and `fastapi/app.py`.

Upload or capture an ID image and review the result. FastAPI provides `POST /api/v1/check` with the multipart field `image`.

### Walkthrough

![Postman document liveness](assets/postman-document-liveness.webp)

![Streamlit document input](assets/streamlit-document-input.webp)

![Streamlit liveness results](assets/streamlit-liveness-results.webp)

## Troubleshooting

- **Python cannot start after moving the demo.** Move the copied `.venv` aside and run `./install.sh` in the extracted project on the destination machine.
- **SDK activation fails.** Confirm the license matches the target device and that the launch terminal has the intended license configuration.
- **Native SDK fails to load.** If the native worker cannot start, check that the engine, model files, and dependency libraries came from the same SDK package.

## Contact & Support

[🌐 Website](https://truverion.tech) · [LinkedIn](https://www.linkedin.com/company/truverion) · [Facebook](https://www.facebook.com/share/1FbpXN8z6x/) · [X](https://x.com/Truverion)

[✉️ Email](mailto:contact@truverion.tech) · [WhatsApp](https://wa.me/17062541372) · [Telegram](https://t.me/truverion) · [Support guide](https://docs.truverion.tech/resources-and-support/contact-and-support)
