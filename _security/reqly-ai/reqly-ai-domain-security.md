---
api_specs:
- filename: reqly-ai-openapi.yml
  format: yaml
  label: Reqly Places API
  slug: reqly-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reqly-ai/openapi/reqly-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: reqly.ai
  spf: true
hosts:
- cert_expires: Feb 20 02:41:26 2027 GMT
  host: www.reqly.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Reqly Places API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reqly Places API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Reqly Places API
provider_slug: reqly-ai
slug: reqly-ai-domain-security
source_filename: reqly-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.reqly.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:41:26 2027 GMT\n  hsts: false\ndomains:\n- domain: reqly.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reqly-ai/security/reqly-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Local Business
- Places
- Business Listings
- Geospatial
- Verified Data
- Read Only
---
