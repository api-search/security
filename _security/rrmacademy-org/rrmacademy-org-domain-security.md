---
api_specs:
- filename: rrmacademy-org-articles-api-openapi.yml
  format: yaml
  label: RRM Academy Articles API
  slug: rrmacademy-org-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-articles-api-openapi.yml
- filename: rrmacademy-org-ask-api-openapi.yml
  format: yaml
  label: RRM Academy Ask API
  slug: rrmacademy-org-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-ask-api-openapi.yml
- filename: rrmacademy-org-bulk-api-openapi.yml
  format: yaml
  label: RRM Academy Bulk API
  slug: rrmacademy-org-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-bulk-api-openapi.yml
- filename: rrmacademy-org-health-api-openapi.yml
  format: yaml
  label: RRM Academy Health API
  slug: rrmacademy-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-health-api-openapi.yml
- filename: rrmacademy-org-mcp-api-openapi.yml
  format: yaml
  label: RRM Academy MCP API
  slug: rrmacademy-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mcp-api-openapi.yml
- filename: rrmacademy-org-mutations-api-openapi.yml
  format: yaml
  label: RRM Academy Mutations API
  slug: rrmacademy-org-mutations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rrmacademy-org/openapi/rrmacademy-org-mutations-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-24'
    index:
    - alpn:
      - h2
      - h3
      target: rrmacademy.org
    published: true
  dnssec: true
  domain: rrmacademy.org
  spf: true
hosts:
- cert_expires: Jan 20 18:15:52 2027 GMT
  host: rrmacademy.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RRM Academy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RRM Academy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: RRM Academy
provider_slug: rrmacademy-org
slug: rrmacademy-org-domain-security
source_filename: rrmacademy-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rrmacademy.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:15:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rrmacademy.org\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: true\n    index:\n    - target: rrmacademy.org\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rrmacademy-org/security/rrmacademy-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Education
- Health
- Reproductive Medicine
- Non-Profit
- Community
---
