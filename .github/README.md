# Web-Check Sentinel

Comprehensive, on-demand open source intelligence for any website.

## Contents

- [About](#about)
- [Screenshot](#screenshot)
- [Live Demo](#live-demo)
- [Mirror](#mirror)
- [Features](#features)
- [Usage](#usage)
- [Deployment](#deployment)
- [Configuration Options](#configuration-options)
- [Developer Setup](#developer-setup)
- [Community](#community)
- [Contributing](#contributing)
- [Bugs](#bugs)
- [License](#license)

## About

Get an insight into the inner workings of a given website: uncover potential attack vectors, analyse server architecture, view security configurations, and learn what technologies a site is using.

The aim is to help you easily understand, optimize and secure your website.

## Screenshot

Expand Screenshot

![Web-Check Sentinel Screenshot](docs/screenshots/screenshot.png)

## Live Demo

A hosted version can be accessed at: **YOUR_LIVE_WEBSITE_URL**

## Mirror

The source code is available in this GitHub repository.

## Features

See the available checks in the application to explore the full list of features and what each one does.

## Usage

### Deployment - Option #1: Netlify

Deploy the application to Netlify using the supported deployment configuration.

### Deployment - Option #2: Vercel

Deploy the application to Vercel using the supported deployment configuration.

### Deployment - Option #3: Hostinger

Deploy the application on Hostinger using the appropriate project configuration.

### Deployment - Option #4: Render

Deploy the application to Render using the supported deployment configuration.

### Deployment - Option #5: Docker

Run the application using Docker:

```bash
docker run -p 3000:3000 lissy93/web-check
```

Then open `localhost:3000`.

### Deployment - Option #6: From Source

Install the prerequisites listed in the Developing section, then run:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
yarn install
yarn build
yarn start
```

## Configuration Options

By default, no configuration is needed.

However, optional environment variables can be configured to enable additional checks or increase rate limits for checks that use external APIs.

### API Keys & Credentials

| Key | Value |
|---|---|
| GOOGLE_CLOUD_API_KEY | Google API key with PageSpeed Insights and Safe Browsing APIs enabled |
| SHODAN_API_KEY | Shodan API key for host names, server information and vulnerability checks |
| CLOUDMERSIVE_API_KEY | Cloudmersive API key for website scanning |
| TRANCO_API_KEY | Tranco API key for domain ranking checks |
| TRANCO_USERNAME | Tranco account email |
| GITHUB_TOKEN | GitHub token for increased API rate limits |
| CERTSPOTTER_TOKEN | CertSpotter API token for subdomain checks |

### Configuration Settings

| Key | Value |
|---|---|
| PORT | Port to serve the API (e.g. 3000) |
| API_ENABLE_RATE_LIMIT | Enable rate limiting for API endpoints |
| PUBLIC_API_TIMEOUT_LIMIT | Timeout limit for API requests in milliseconds |
| API_CORS_ORIGIN | Configure allowed origins |
| API_DISABLED_CHECKS | Comma-separated list of checks to disable |
| API_ENABLED_CHECKS | Run only the specified checks |
| API_BLOCKED_HOSTS | Hosts that must never be scanned |
| CHROME_PATH | Path to the Chromium executable |
| DISABLE_GUI | Disable the graphical interface |
| PUBLIC_API_ENDPOINT | Configure the API endpoint |

All values are optional.

You can add these as environment variables. Either put them directly into an `.env` file in the project's root, or configure them through your hosting provider, Docker environment, or your own environment variable management system.

Note that values prefixed with `PUBLIC_` are read by the frontend at build time, so you need to rebuild after changing them.

## Developer Setup

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd YOUR_PROJECT_FOLDER
```

Install dependencies:

```bash
yarn install
```

Start the development server:

```bash
yarn dev
```

You'll need Node.js (v22.23.4+ or v24.16+) installed, along with Yarn and Git.

Some checks also require Chromium, traceroute and DNS utilities to be installed within your environment. These checks will be skipped if those packages are unavailable.

## Community

### Contributing

Contributions of any kind are welcome and appreciated.

To get started, fork the repository, make your changes, add, commit and push the code, then open a pull request.

If you're new to GitHub or open source, the Git documentation can help you get started.

## Bugs

If you've found something that doesn't work as expected, or would like to suggest an improvement, please raise an issue in the GitHub repository.

For bug reports, include:
- Steps to reproduce the issue.
- Relevant system information.
- Error messages or logs.
- Screenshots, if applicable.

## License

This project retains the original MIT License and applicable copyright notices.

See the [LICENSE](LICENSE) file for complete license information.

---

<p align="center">

**Web-Check Sentinel**

*Thanks for visiting!*

</p>
