---
api_specs:
- filename: elements-configuration-api-openapi.yml
  format: yaml
  label: Stoplight Elements Configuration API
  slug: elements-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements/openapi/elements-configuration-api-openapi.yml
- filename: elements-integration-api-openapi.yml
  format: yaml
  label: Stoplight Elements Integration API
  slug: elements-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elements/openapi/elements-integration-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "cloudflare.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stoplight.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  7 06:05:27 2027 GMT
  host: stoplight.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stoplight Elements Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stoplight Elements, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Stoplight Elements
provider_slug: elements
slug: elements-domain-security
source_filename: elements-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stoplight.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:05:27 2027 GMT\n  hsts: null\ndomains:\n- domain: stoplight.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"cloudflare.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elements/security/elements-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- API Documentation
- Developer Tools
- Documentation
- Interactive Docs
- OpenAPI
- React
- Web Components
---
