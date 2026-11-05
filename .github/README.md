# 🛡️ WebCheck Sentinel

### See Beyond the Website.

**WebCheck Sentinel** is a website reconnaissance and security analysis platform that brings publicly accessible website intelligence into one place.

A website is more than what appears on the screen. Behind every domain are DNS records, servers, certificates, technologies, and security configurations. Sentinel helps explore these technical details through a centralized interface.

> Explore the infrastructure. Understand the configuration. Discover what a website reveals.

---

## 🌐 Why WebCheck Sentinel?

Understanding a website's technical environment often requires checking multiple tools and services.

WebCheck Sentinel brings several website analysis checks together, helping users explore a website's publicly available technical information without switching between multiple platforms.

## 🔍 What Can You Discover?

| Analysis Area | What It Helps You Explore |
|---|---|
| Domain & DNS Intelligence | DNS records, domain information and IP addresses |
| SSL/TLS Inspection | SSL certificates and TLS connection details |
| HTTP Security | HTTP response headers and security configurations |
| Server Intelligence | Server information, location and open ports |
| Technology Detection | Technologies and frameworks used by a website |
| Website Analysis | Cookies, redirects, trackers and related information |
| Threat Intelligence | Available threat and vulnerability-related checks |

*The listed analysis capabilities are inherited from the upstream Web-Check implementation.*

## ⚙️ How It Works

1. **Enter a Website** – Provide a domain or website URL.
2. **Initiate Analysis** – The application runs its available website checks.
3. **Collect Information** – Relevant technical information is retrieved through the configured checks and services.
4. **Explore Results** – Review the collected information through the analysis dashboard.

## 🧰 Technology Stack

This repository retains the technology stack of its upstream implementation. The main technologies include:

- Astro
- TypeScript and JavaScript
- React and Svelte
- Node.js
- Express.js
- Yarn

Refer to `package.json` for the complete dependency list.

## 🚀 Run Locally

### Prerequisites

- Node.js compatible with the project
- Yarn package manager
- Git

### Installation

```bash
git clone https://github.com/rupasribakka/web-check-sentinel.git
cd web-check-sentinel
yarn install
```

### Development

```bash
yarn dev
```

Open the local development URL displayed in your terminal.

### Production Build

```bash
yarn build
yarn start
```

Some analysis checks depend on external API credentials or system tools. Refer to `.env.sample` for the available configuration options.

## 🔗 Live Demo

**Coming soon.**

## 📁 Project Structure

```text
web-check-sentinel/
├── api/                  # Website analysis API endpoints
├── public/               # Static assets
├── src/
│   ├── client/           # Frontend application
│   ├── components/       # UI components
│   ├── data/              # Analysis configuration
│   ├── layouts/           # Page layouts
│   └── pages/             # Application pages
├── server.js              # Application server
├── package.json           # Dependencies and scripts
└── README.md
```

## ⚠️ Responsible Use

Use website analysis tools only on domains you own or have explicit permission to assess. Some checks rely on third-party services and may have rate limits or availability restrictions.

## 🙌 Credits & Acknowledgements

WebCheck Sentinel is based on **[Web-Check](https://github.com/Lissy93/web-check)**, originally created by **[Alicia Sykes (Lissy93)](https://github.com/Lissy93)**.

The upstream project provided the foundation for the website analysis functionality and application structure. Original copyright notices and the MIT license are retained.

This repository is an independently maintained derivative project and is not an official release of Web-Check.

## 📄 License

This project retains the original **MIT License**. See the [`LICENSE`](LICENSE) file for the complete license terms and copyright notice.

---

<p align="center">
  <b>WebCheck Sentinel</b><br/>
  See Beyond the Website.
</p>
