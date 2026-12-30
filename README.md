<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Truverion/.github/c2adb4bb4ab4314185fb13701be2771d1ad6f2c1/profile/assets/truverion-logo-dark.svg">
  <img src="assets/truverion-logo.svg" alt="Truverion" width="240">
</picture>

# ID Document Liveness Detection SDK for Linux

Use Truverion’s document anti-spoofing SDK to check an ID capture for signs of a screen replay, a printed copy, or portrait replacement. The Linux demo runs offline and reports a separate integrity score for each check.

Review a sample in Streamlit or use the local FastAPI service to add document presentation attack detection to an eKYC workflow on your own infrastructure.

[ID Document Liveness Detection SDK](https://truverion.tech/id-document-liveness-detection-sdk/) · [Linux Document Liveness API](https://docs.truverion.tech/id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/api-reference) · [Request a Free Trial](https://truverion.tech/contact-us/)

## Download the demo

Demo downloads are available by request.

1. **[Request access](mailto:contact@truverion.tech?subject=Demo%20access%20request%20%E2%80%94%20Truverion-ID-Document-Liveness-Detection-Demo.zip).** Include the email address associated with the Google account you’ll use to download the demo.
2. **[Download Truverion-ID-Document-Liveness-Detection-Demo.zip](https://drive.google.com/file/d/10QSh2h9P1b0Eio_-DMZXl0hrYWeax4_M/view?usp=sharing).** Once access is granted, sign in with that account, extract the ZIP, and follow the [setup instructions](#setup).

[Platform guide](https://docs.truverion.tech/id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application) · [Requirements](#requirements) · [Setup](#setup) · [Walkthrough](#walkthrough) · [Support](#contact--support)

## Features

- ID document liveness detection
- Document anti-spoofing
- Presentation attack detection
- Printed document copy detection
- Screen replay detection
- Document liveness result analysis
- Offline document processing
- On-premises deployment
- Python integration
- Streamlit demonstration interface
- FastAPI REST endpoint
- Hardware-based offline license activation

## How ID Document Liveness Detection Works

OCR can read a passport number from a picture displayed on a phone. Document liveness detection checks the capture for signs of a screen replay, printed copy, or portrait replacement. A readable document can still fail this check.

### Document Recognition vs. Document Liveness Detection

| Capability | Document Recognition | Document Liveness Detection |
|---|---|---|
| Primary purpose | Extract identity data | Assess document presentation |
| Technology | OCR and computer vision | AI-based anti-spoofing |
| Output | Structured document data | Liveness assessment |
| Screen replay detection | Outside its primary scope | Supported |
| Printed copy detection | Outside its primary scope | Supported |
| Offline deployment | Supported | Supported |

### Recommended Identity Verification Workflow

1. Capture an identity document.
2. Assess document liveness.
3. Extract document fields with the [Linux OCR demo](https://github.com/Truverion/Truverion-ID-Document-Recognition-Demo).
4. Capture a selfie and [assess facial liveness](https://github.com/Truverion/Truverion-Face-Liveness-Detection-Demo).
5. [Compare the selfie with the document portrait](https://github.com/Truverion/Truverion-Face-Recognition-Demo).
6. Apply the application's verification policy.

A successful document liveness check alone does not
establish document authenticity.

### Related SDKs

- [ID Document Recognition SDK](https://truverion.tech/id-document-recognition-sdk/)
- [Face Recognition SDK](https://truverion.tech/face-recognition-sdk/)
- [Face Liveness Detection SDK](https://truverion.tech/face-liveness-detection-sdk/)

### Technical Resources

- [Can a Genuine ID Fail a Document Liveness Check?](https://truverion.tech/blogs/genuine-id-fail-document-liveness-check/)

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

Use the hardware ID to request an offline license, then save the issued `license.txt` beside `run_all.sh`. Truverion provides offline licenses for Linux demos. `-h` is also accepted.

## Sample application

| Mode | Command | Open locally |
| --- | --- | --- |
| Streamlit | `./run_all.sh -s` | Use the URL printed by the launcher, starting at port 8501. |
| FastAPI | `./run_all.sh -f` | [localhost:9000/docs](http://127.0.0.1:9000/docs) |

Use separate terminals to run both services. The entry points are `streamlit/app.py` and `fastapi/app.py`.

Upload or capture an ID image and review the result. FastAPI provides `POST /api/v1/check` with the multipart field `image`.

### Walkthrough

For local testing, send `POST http://127.0.0.1:9000/api/v1/check`. Use this loopback address in place of `0.0.0.0` shown in Postman. The screenshot uses `/process_image`, an alias for the same upload handler.

![Document liveness upload and integrity scores in Postman](assets/postman-document-liveness.webp)

![Streamlit document input](assets/streamlit-document-input.webp)

![Streamlit liveness results](assets/streamlit-liveness-results.webp)

## Troubleshooting

- **Python cannot start after moving the demo.** Move the copied `.venv` aside and run `./install.sh` in the extracted project on the destination machine.
- **SDK activation fails.** Confirm the license matches the target device and that `license.txt` is beside `run_all.sh`.
- **Native SDK fails to load.** If the native worker cannot start, check that the engine, model files, and dependency libraries came from the same SDK package.

## When should I retry a document liveness check?

If the document is cropped, blurred, or obscured by glare, capture it again with all four corners visible. Keep a failed capture separate from a decision about document authenticity. Review repeated failures according to your verification policy.

## Licensing and Evaluation

The Truverion ID Document Liveness Detection SDK is available for evaluation and commercial deployment.

- 30-day free evaluation license
- Perpetual commercial license
- One-time payment
- Unlimited document liveness checks within licensed deployments
- No per-verification fees

[View Pricing and Licensing](https://truverion.tech/pricing/) · [Request a Free Trial](https://truverion.tech/contact-us/)

## Contact & Support

Contact us for SDK access, offline licensing, or Linux integration help.

<p>
  <img src="https://api.iconify.design/material-symbols/mail-rounded.svg?color=%23526473" width="16" height="16" alt="Email"> : <a href="mailto:contact@truverion.tech">contact@truverion.tech</a><br>
  <img src="https://api.iconify.design/logos/whatsapp-icon.svg" width="16" height="16" alt="WhatsApp"> : <a href="https://wa.me/17062541372">+1 (706) 254-1372</a><br>
  <img src="https://api.iconify.design/logos/telegram.svg" width="16" height="16" alt="Telegram"> : <a href="https://t.me/truverion">@truverion</a>
</p>

[Demo documentation](https://docs.truverion.tech/id-documents/id-document-liveness-detection-sdk/desktop-and-server/linux/sample-application) · [Support request guide](https://docs.truverion.tech/resources-and-support/contact-and-support)

<p>
  <a href="https://truverion.tech"><img src="https://raw.githubusercontent.com/Truverion/.github/75998e612f209fe737915818ab7ba93ee8af9c24/profile/assets/contact/truverion-mark.svg" width="24" height="24" alt="Truverion website"></a>
  &emsp;
  <a href="https://www.linkedin.com/company/truverion"><img src="https://api.iconify.design/devicon/linkedin.svg" width="24" height="24" alt="Truverion on LinkedIn"></a>
  &emsp;
  <a href="https://www.facebook.com/truverion"><img src="https://api.iconify.design/logos/facebook.svg" width="24" height="24" alt="Truverion on Facebook"></a>
  &emsp;
  <a href="https://x.com/Truverion"><img src="https://api.iconify.design/fa6-brands/square-x-twitter.svg" width="24" height="24" alt="Truverion on X"></a>
</p>
