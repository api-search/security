---
api_specs:
- filename: alai-external-api-api-openapi.yml
  format: yaml
  label: Alai External API
  slug: alai-external-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-external-api-api-openapi.yml
- filename: alai-modern-slides-api-api-openapi.yml
  format: yaml
  label: Alai Modern Slides API
  slug: alai-modern-slides-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alai/openapi/alai-modern-slides-api-api-openapi.yml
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
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: getalai.com
  spf: true
hosts:
- cert_expires: Jan 13 20:35:06 2027 GMT
  host: getalai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Alai
provider_slug: alai
slug: alai-domain-security
source_filename: alai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getalai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 20:35:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getalai.com\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alai/security/alai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Presentation
- Software-as-a-Service
- Productivity
- Design
---
