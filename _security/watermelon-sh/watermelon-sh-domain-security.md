---
api_specs:
- filename: watermelon-sh-catalog-api-openapi.yml
  format: yaml
  label: Watermelon Catalog API
  slug: watermelon-sh-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-catalog-api-openapi.yml
- filename: watermelon-sh-docs-api-openapi.yml
  format: yaml
  label: Watermelon Docs API
  slug: watermelon-sh-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-docs-api-openapi.yml
- filename: watermelon-sh-products-api-openapi.yml
  format: yaml
  label: Watermelon Products API
  slug: watermelon-sh-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-products-api-openapi.yml
- filename: watermelon-sh-studio-api-openapi.yml
  format: yaml
  label: Watermelon Studio API
  slug: watermelon-sh-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watermelon-sh/openapi/watermelon-sh-studio-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: watermelon.sh
  spf: false
hosts:
- cert_expires: Feb 25 09:09:40 2027 GMT
  host: watermelon.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Watermelon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Watermelon, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Watermelon
provider_slug: watermelon-sh
slug: watermelon-sh-domain-security
source_filename: watermelon-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: watermelon.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:09:40 2027 GMT\n  hsts: false\ndomains:\n- domain: watermelon.sh\n  dnssec: false\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/watermelon-sh/security/watermelon-sh-domain-security.yml
summary_line: TLSv1.3
tags:
- Design
- Startups
- UI
- Component Library
- Artificial Intelligence
---
