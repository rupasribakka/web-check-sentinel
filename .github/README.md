# Web-Check Sentinel
### Website Security & Intelligence Platform

<p align="center">
  **Discover. Analyze. Secure.**
</p>

<p align="center">
  An open-source website reconnaissance and security analysis platform designed to help users explore website infrastructure, identify potential security concerns, and understand publicly accessible technical information.
</p>

<p align="center">
  ![License](https://img.shields.io/badge/License-MIT-blue.svg)
  ![Framework](https://img.shields.io/badge/Framework-Astro-orange.svg)
  ![Focus](https://img.shields.io/badge/Focus-Cybersecurity-red.svg)
  ![Platform](https://img.shields.io/badge/Platform-Web-lightgrey.svg)
</p>

---

## Contents

- [About](#about)
- [Screenshot](#screenshot)
- [Live Demo](#live-demo)
- [Features](#features)
- [Usage](#usage)
- [Deployment](#deployment)
- [Configuration Options](#configuration-options)
- [Developer Setup](#developer-setup)
- [Responsible Usage](#responsible-usage)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## About

Web-Check Sentinel is a website intelligence and security analysis platform that brings multiple website inspection capabilities together in one place.

It helps users explore the inner workings of a website by examining publicly accessible information, understanding server infrastructure, reviewing security configurations, and identifying technologies used by websites.

### Problem Statement

Website reconnaissance often requires multiple tools to collect information about domains, IP addresses, SSL certificates, server configurations, and security headers.

Switching between different services can make the analysis process time-consuming and complicated.

Web-Check Sentinel aims to simplify this process through a centralized interface that makes website inspection more accessible and organized.

## Screenshot

Explore the Web-Check Sentinel interface.

<!-- Replace with your actual screenshot -->

![Web-Check Sentinel Dashboard](docs/screenshots/dashboard.png)

## Live Demo

**Live Application:** YOUR_DEPLOYED_WEBSITE_URL

## Features

Web-Check Sentinel provides a collection of website inspection and reconnaissance checks.

| Category | Description |
|---|---|
| IP Information | Retrieve website IP-related details |
| DNS Analysis | Examine domain DNS records |
| SSL/TLS | Inspect SSL certificates and connection security |
| Security Headers | Review HTTP security headers |
| Technology Detection | Identify technologies used by websites |
| Server Information | Explore publicly available server details |
| Domain Information | Examine domain-related information |
| Network Analysis | Inspect available network information |
| Performance Analysis | Explore website performance indicators |
| Security Checks | Identify potential website security concerns |

*The availability of results depends on individual checks, external APIs, and configuration.*

## Usage

1. Open Web-Check Sentinel.
2. Enter the target website URL or domain.
3. Select or run the available analysis checks.
4. Wait for the inspection results.
5. Explore the collected website information and security insights.

Use only authorized targets and follow applicable usage restrictions.

## Deployment

The application can be deployed using a supported hosting environment.

Possible deployment options include:

- Netlify
- Vercel
- Render
- Docker
- Self-hosted deployment

Deployment configuration may vary depending on API requirements and environment variables.

## Configuration Options

The application supports optional environment variables for configuring API integrations, server behavior, and available checks.

### API Keys

| Variable | Purpose |
|---|---|
| GOOGLE_CLOUD_API_KEY | Enables supported Google API checks |
| SHODAN_API_KEY | Enables supported Shodan checks |
| CLOUDMERSIVE_API_KEY | Enables Cloudmersive integration |
| TRANCO_API_KEY | Supports domain ranking checks |
| GITHUB_TOKEN | Supports GitHub-related checks |
| CERTSPOTTER_TOKEN | Supports certificate and subdomain checks |

### Application Settings

| Variable | Purpose |
|---|---|
| PORT | API server port |
| API_ENABLE_RATE_LIMIT | Controls API rate limiting |
| PUBLIC_API_TIMEOUT_LIMIT | Sets API request timeout |
| API_CORS_ORIGIN | Configures allowed origins |
| API_DISABLED_CHECKS | Disables selected checks |
| API_ENABLED_CHECKS | Enables selected checks |
| API_BLOCKED_HOSTS | Defines hosts that must not be scanned |
| CHROME_PATH | Sets Chromium executable path |
| DISABLE_GUI | Disables the graphical interface |
| PUBLIC_API_ENDPOINT | Configures the API endpoint |

All configuration options are optional unless required by a particular integration.

Add required values to an `.env` file in the project root. Never commit API keys or other secrets to GitHub.

## Developer Setup

### Prerequisites

Make sure you have the following installed:

- Node.js (compatible project version)
- Yarn
- Git
- Chromium (for checks that require it)

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd YOUR_PROJECT_FOLDER
```

**3. Install dependencies**

```bash
yarn install
```

**4. Start the development server**

```bash
yarn dev
```

**5. Build for production**

```bash
yarn build
```

**6. Start the production application**

```bash
yarn start
```

Open the local URL displayed in your terminal to access the application.

## Responsible Usage

This platform is intended for educational purposes and authorized security analysis.

- Analyze websites only when you have permission or a legitimate basis.
- Respect website terms of service and applicable laws.
- Do not use the platform for unauthorized access or malicious activities.
- Protect API credentials and sensitive information.

## Acknowledgements

This project builds upon the open-source [Web Check](https://github.com/Lissy93/web-check) project.

We acknowledge the original project and its contributions to open-source website reconnaissance and security analysis.

## License

This project retains the original MIT License and applicable copyright notices.

See the [LICENSE](LICENSE) file for complete license information.

---

<p align="center">
  **Web-Check Sentinel**
  <br/>
  <i>Explore the Web. Understand Its Security.</i>
</p>
