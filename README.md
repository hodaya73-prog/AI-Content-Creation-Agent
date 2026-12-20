<p align="center">
  <img src="https://raw.githubusercontent.com/hodaya73-prog/hodaya73-prog/main/assets/branding-banner.png" alt="sAImplicity — Intelligence meets simplicity" width="100%">
</p>

# AI Content Creation Agent

**From a short request to a review-ready social media post.**

A brand-aware AI content workflow designed for businesses and creators who need consistent social media content without manually combining copywriting, image generation and visual editing.

> **Portfolio case study · Prototype.** This repository describes the project and its design. The implementation is maintained privately. The email webhook and local workflow have been implemented; the production deployment and Make email scenario still require completion and validation.

## The business challenge

Creating a branded post often involves several separate tasks: finding an idea, drafting a caption, generating an image, checking the result and adapting it to the platform. This project brings those tasks into a single guided workflow while keeping the creator in control of publication.

## The solution

- **Email-based request:** initiate a content request through an email integration designed around a webhook.
- **Content agent:** draft a message, caption and hashtags using a defined brand voice.
- **Image generation:** create background imagery suited to the requested social media format.
- **Review agent:** evaluate the wording, visual suitability and brand consistency; request revisions when necessary.
- **Editable visual layer:** adjust typography, positioning, colors and logo placement separately from the generated image, including Hebrew text.
- **Human approval:** review the draft before downloading or publishing it. The prototype does not automatically publish posts.

## Architecture

```mermaid
flowchart TD
    A["Email request"]
    B["Make email integration<br/>(planned deployment)"]
    C["Node.js request handler"]
    D["AI content agent"]
    E["Structured output validation"]
    F["Image generation provider"]
    G["Content & visual review agent"]
    H["Editable browser preview"]
    I["Human review & PNG export"]
    A --> B --> C --> D --> E --> F --> G
    G -->|Revision required| D
    G -->|Accepted| H --> I
    classDef planned fill:#f6e9c8,stroke:#9b773d,color:#322617
    class B planned
```

The diagram shows the intended end-to-end flow; the email integration is not yet deployed as a verified live service.

## Illustrative output

| Input | Example draft |
|---|---|
| **Request** | A warm Sunday morning Instagram Story about gratitude |
| **Headline** | A little gratitude makes room for a beautiful day. |
| **Caption** | Begin with one small moment of appreciation. Let it be the gentle start of something good. |
| **Visual direction** | Soft morning light, warm neutral colors, open space for text |
| **Format** | 9:16 Story, with separately editable text and brand signature |

*This is an illustrative example for the portfolio, not a recorded live agent response.*

## Engineering and quality

| Area | Implementation |
|---|---|
| Agent orchestration | Claude Managed Agents and structured brief validation |
| Backend | Node.js |
| Images | OpenAI / Gemini provider integration, with a local mock mode |
| Automation | Email webhook; Make integration planned |
| Security | Input and file validation, request limits, and credential separation |
| Testing | Offline tests, including content, email handling, review and security checks |

Project documentation records **41 passing security checks** after the second refinement cycle. These were performed against the local server with simulated AI and image outputs; they are not a production security certification. The current portfolio publication does not independently rerun those tests.

## Status

- [x] Content and review agents implemented
- [x] Image-format selection and editable visual output
- [x] Email webhook implemented
- [x] Offline tests documented
- [ ] Live email automation, production deployment and end-to-end validation
- [ ] Recorded demonstration

## Creator & attribution

**Hodaya Kakun | sAImplicity**  
[GitHub portfolio](https://github.com/hodaya73-prog)

An applied AI course project adapted for a positive-content brand, based on the course template [MaceTenth/ad-agents](https://github.com/MaceTenth/ad-agents). The adaptation and business workflow are presented here as a portfolio case study. Original course source code is not distributed in this repository.
