---
api_specs:
- filename: email-validation-org-a2a-api-openapi.yml
  format: yaml
  label: Email-Validation.org A2A API
  slug: email-validation-org-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-a2a-api-openapi.yml
- filename: email-validation-org-account-api-openapi.yml
  format: yaml
  label: Email-Validation.org Account API
  slug: email-validation-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-account-api-openapi.yml
- filename: email-validation-org-bulk-jobs-api-openapi.yml
  format: yaml
  label: Email-Validation.org Bulk jobs API
  slug: email-validation-org-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-bulk-jobs-api-openapi.yml
- filename: email-validation-org-mcp-api-openapi.yml
  format: yaml
  label: Email-Validation.org MCP API
  slug: email-validation-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-mcp-api-openapi.yml
- filename: email-validation-org-service-api-openapi.yml
  format: yaml
  label: Email-Validation.org Service API
  slug: email-validation-org-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-service-api-openapi.yml
- filename: email-validation-org-validation-api-openapi.yml
  format: yaml
  label: Email-Validation.org Validation API
  slug: email-validation-org-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-validation-org/openapi/email-validation-org-validation-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security@email-validation.org"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-18'
    index:
    - alpn:
      - h2
      - h3
      target: email-validation.org
    published: true
  dnssec: true
  domain: email-validation.org
  spf: true
hosts:
- cert_expires: Jan 23 03:18:13 2027 GMT
  host: email-validation.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 19 07:14:15 2027 GMT
  host: api.email-validation.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 03:18:13 2027 GMT
  host: api-eu.email-validation.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Email-Validation.org Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Email-Validation.org, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Email-Validation.org
provider_slug: email-validation-org
slug: email-validation-org-domain-security
source_filename: email-validation-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: email-validation.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:18:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.email-validation.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:14:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-eu.email-validation.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:18:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: email-validation.org\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security@email-validation.org\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n\
  \    published: true\n    index:\n    - target: email-validation.org\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/email-validation-org/security/email-validation-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email
- Validation
- Verification
---
