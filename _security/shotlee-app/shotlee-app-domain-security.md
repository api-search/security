---
api_specs:
- filename: shotlee-app-blog-api-openapi.yml
  format: yaml
  label: Shotlee Blog API
  slug: shotlee-app-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-blog-api-openapi.yml
- filename: shotlee-app-health-api-openapi.yml
  format: yaml
  label: Shotlee Health API
  slug: shotlee-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-health-api-openapi.yml
- filename: shotlee-app-llms-txt-api-openapi.yml
  format: yaml
  label: Shotlee Llms.txt API
  slug: shotlee-app-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shotlee-app/openapi/shotlee-app-llms-txt-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-24'
    index:
    - alpn:
      - h2
      target: www.shotlee.app
    published: true
  dnssec: false
  domain: shotlee.app
  spf: true
hosts:
- cert_expires: Jan 20 17:19:20 2027 GMT
  host: shotlee.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shotlee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shotlee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shotlee
provider_slug: shotlee-app
slug: shotlee-app-domain-security
source_filename: shotlee-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shotlee.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 17:19:20 2027 GMT\n  hsts: false\ndomains:\n- domain: shotlee.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: true\n    index:\n    - target: www.shotlee.app\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/shotlee-app/security/shotlee-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Health
- Tracking
- GLP-1
- Peptide
- Mobile
---
