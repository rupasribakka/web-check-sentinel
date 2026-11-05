# WebCheck Sentinel

### Website Reconnaissance & Security Analysis Platform

WebCheck Sentinel is a website analysis platform designed to help users understand a website's publicly accessible information, infrastructure, technologies, and security configuration.

It is based on the open-source [Web-Check](https://github.com/Lissy93/web-check) project and retains its original MIT license and attribution.

## Overview

WebCheck Sentinel provides a centralized interface for examining publicly available website information. It helps users explore website infrastructure and identify useful security-related observations.

## Features

- **DNS Analysis** – Explore domain DNS records.
- **SSL/TLS Analysis** – Examine SSL certificates and TLS configuration.
- **HTTP Security Headers** – Inspect security-related HTTP response headers.
- **IP & Server Information** – View publicly available IP and server details.
- **Open Port Checks** – Examine available port information.
- **Technology Detection** – Identify technologies used by a website.
- **Website Information** – Explore redirects, cookies, and other website details.

*These features are inherited from the upstream Web-Check implementation.*

## Technology Stack

The project uses the technologies and dependencies provided by the original implementation. Refer to `package.json` for the exact dependency list.

## Getting Started

### Prerequisites

- Node.js (version compatible with the project)
- Yarn
- Git

### Installation

```bash
git clone https://github.com/rupasribakka/web-check-sentinel.git
cd web-check-sentinel
yarn install
```

### Run locally

```bash
yarn dev
```

Open the local URL displayed in your terminal.

### Production

```bash
yarn build
yarn start
```

## Live Demo

Coming soon.

## Project Structure

- `src/` – Frontend application and UI components.
- `api/` – Website analysis API endpoints.
- `public/` – Static assets and resources.
- `server.js` – Application server.
- `package.json` – Project dependencies and scripts.

## Credits & License

This project is based on **[Web-Check by Alicia Sykes (Lissy93)](https://github.com/Lissy93/web-check)**.

The original project is licensed under the MIT License. The original copyright and license notices are retained in the `LICENSE` file.

This repository is a separately maintained derivative project and is not an official Web-Check release.

Original author: [Alicia Sykes (Lissy93)](https://github.com/Lissy93)

---

**WebCheck Sentinel** | Website Reconnaissance & Security Analysis
