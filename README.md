# EMR API Documentation

This repository contains the official documentation for the Spakinect EMR API. The documentation is built using [Docusaurus](https://docusaurus.io/) and powered by [Redocusaurus](https://redocusaurus.dev/) for elegant and interactive API endpoint displays.

## 🚀 Getting Started

Follow these steps to set up and run the documentation site locally for development.

### Clone the Repository

```bash
git clone https://github.com/spakinect/emr-api-docs.git
```

### Install Dependencies

Navigate to the project directory and install all required packages.

```bash
cd emr-api-docs
npm install
```

### Create API Specification Directory

The API documentation is generated from an OpenAPI JSON file. Create a directory to store your specification.

```bash
mkdir api
```

### API Specification Structure

The OpenAPI spec is split into modular YAML files for maintainability:

```
api/
├── emr-openapi.yaml          # Root file - edit this to add paths/schemas
├── emr-openapi.json          # Bundled output (auto-generated, do not edit)
├── paths/                    # One file per endpoint
│   ├── appointments.yaml
│   ├── treatments.yaml
│   ├── gfes.yaml
│   ├── visits.yaml
│   ├── cancel.yaml
│   ├── in-person.yaml
│   ├── webhooks.yaml
│   └── subscriptions.yaml
└── components/
    ├── security.yaml
    ├── responses.yaml        # Shared error responses
    └── schemas/              # Schemas grouped by domain
        ├── appointment.yaml
        ├── patient.yaml
        ├── treatment.yaml
        ├── visit.yaml
        ├── in-person.yaml
        ├── webhook.yaml
        └── common.yaml
```

- **Edit** the YAML files in `api/` when updating the API spec
- **Build** runs `npm run bundle` to merge everything into `emr-openapi.json` for Docusaurus
- Run `npm run bundle` alone to regenerate the JSON without a full build

### Run the Development Server

Start the local server to view the documentation.

```bash
npm run start
```
This command will build your site and automatically open it in your browser.

## Deployment

Pushes to `main` deploy automatically via `.github/workflows/deploy.yml`.

In the GitHub repo, set **Settings > Pages > Source** to **GitHub Actions** (not a `gh-pages` branch).