# PhishLens | AI Phishing Email Analyzer

**Eric Symanski — Cybersecurity portfolio project**

Python | Flask | Ollama | Local AI | Email security

## Overview

PhishLens is a privacy-conscious educational prototype that helps users recognize common phishing warning signs, interpret heuristic risk scores, and identify appropriate security actions. Originally developed for AI 201 at Grand Valley State University in December 2026, it combines rule-based analysis with optional local AI explanations.

## Application Preview

![Final application interface](screenshots/newsletter-final-interface.png)

*Final interface analyzing a simulated newsletter.*

## Features

- Browser-based email analysis interface
- Heuristic risk scoring and Low, Moderate, and High classifications
- Optional local AI explanations using Ollama
- Simulated email examples and recommended security actions
- Rule-based functionality when AI is unavailable

## High-Level Architecture

```mermaid
flowchart LR
    A[Email input] --> B[Local analysis]
    B --> C[Risk assessment]
    B --> D[Optional local AI explanation]
    C --> E[Analysis report]
    D --> E
```

The language model explains detected indicators rather than determining the risk score. This diagram intentionally omits implementation details.

## Demonstrations

### Urgent account notification

![Urgent account AI review](screenshots/urgent-account-ai-review.png)

Simulated high-risk email demonstrating common phishing warning signs.

### Gift card request

![Gift card AI review](screenshots/gift-card-ai-review.png)

Partial analysis of a simulated financial social engineering message.

### Routine meeting notification

![Meeting analysis](screenshots/meeting-analysis.png)

Partial analysis of a simulated low-risk message. Low risk does not establish safety.

## Testing and Validation

| Test category | Prototype result |
| --- | --- |
| Automated heuristic tests | 15 passed |
| HTTP smoke tests | 2 passed |
| Manual browser testing | Completed |
| Local AI integration | Manually tested |

These results validate defined test cases, not real-world phishing detection accuracy.

## Privacy and Limitations

The default prototype processes emails locally and does not open submitted links. Use simulated or redacted emails for demonstrations. Heuristic analysis may produce false positives or negatives, and AI explanations may be inaccurate. Sender authentication, attachment scanning and live URL reputation checks are not implemented. PhishLens is not a replacement for enterprise email security tools.

## Development Process

Developed using AI-assisted coding (vibe coding), requirements definition, iterative troubleshooting, human review and automated testing.

![Early application interface](screenshots/early-interface.png)

*An earlier iteration of the application interface.*

## Project Status and Source Availability

Version 0.1.0 — educational prototype. Potential future development and commercialization are being explored.

This repository is a public portfolio showcase, not a software distribution. The application source code and development history remain private. Selected code walkthroughs and application demonstrations may be available upon request.

## Author

**Eric Symanski** | Cybersecurity Major, Computer Science Minor | Grand Valley State University

[LinkedIn](https://www.linkedin.com/in/eric-symanski/) | [GitHub](https://github.com/EricSymanski)

Copyright © 2026 Eric Symanski. All rights reserved.
