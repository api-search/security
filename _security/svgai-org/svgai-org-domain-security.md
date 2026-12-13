---
api_specs:
- filename: svgai-org-account-api-openapi.yml
  format: yaml
  label: SVG AI Account API
  slug: svgai-org-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-account-api-openapi.yml
- filename: svgai-org-generation-api-openapi.yml
  format: yaml
  label: SVG AI Generation API
  slug: svgai-org-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-generation-api-openapi.yml
- filename: svgai-org-vectorization-api-openapi.yml
  format: yaml
  label: SVG AI Vectorization API
  slug: svgai-org-vectorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/svgai-org/openapi/svgai-org-vectorization-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: svgai.org
  spf: true
hosts:
- cert_expires: Jan 23 02:25:54 2027 GMT
  host: svgai.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SVG AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SVG AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SVG AI
provider_slug: svgai-org
slug: svgai-org-domain-security
source_filename: svgai-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: svgai.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: svgai.org\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"globalsign.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/svgai-org/security/svgai-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- SVG
- Graphics
- Generator
---
