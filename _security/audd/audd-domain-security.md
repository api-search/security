---
api_specs:
- filename: audd-account-api-oauth-api-openapi.yml
  format: yaml
  label: AudD Account API (OAuth)
  slug: audd-account-api-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-account-api-oauth-api-openapi.yml
- filename: audd-recognition-api-openapi.yml
  format: yaml
  label: AudD Recognition API
  slug: audd-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-recognition-api-openapi.yml
- filename: audd-agent-payments-api-openapi.yml
  format: yaml
  label: AudD Agent payments API
  slug: audd-agent-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-agent-payments-api-openapi.yml
- filename: audd-custom-catalog-api-openapi.yml
  format: yaml
  label: AudD Custom catalog API
  slug: audd-custom-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-custom-catalog-api-openapi.yml
- filename: audd-streams-api-openapi.yml
  format: yaml
  label: AudD Streams API
  slug: audd-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audd/openapi/audd-streams-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-19'
    index:
    - alpn:
      - h2
      - h3
      target: audd.io
    published: true
  dnssec: true
  domain: audd.io
  spf: true
hosts:
- cert_expires: Feb  9 19:02:11 2027 GMT
  host: audd.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 03:44:00 2027 GMT
  host: docs.audd.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  9 14:52:19 2027 GMT
  host: api.audd.io
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AudD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AudD, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AudD
provider_slug: audd
slug: audd-domain-security
source_filename: audd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: audd.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:02:11 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.audd.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:44:00 2027 GMT\n  hsts: false\n- host: api.audd.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:52:19 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: audd.io\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-19'\n    published: true\n    index:\n    - target: audd.io\n      alpn:\n      - h2\n      - h3\n\
  \    agents: []\n"
source_yaml_url: https://artifacts.apis.io/audd/security/audd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Music
- Music Recognition
- Audio
- Fingerprinting
- Audio Identification
- Content Analysis
- Copyright Protection
- Stream Monitoring
- AI Agents
- MCP
- Agentic Commerce
---
