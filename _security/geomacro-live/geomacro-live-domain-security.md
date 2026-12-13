---
api_specs:
- filename: geomacro-live-finds-api-openapi.yml
  format: yaml
  label: Geomacro Finds API
  slug: geomacro-live-finds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-finds-api-openapi.yml
- filename: geomacro-live-health-api-openapi.yml
  format: yaml
  label: Geomacro Health API
  slug: geomacro-live-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-health-api-openapi.yml
- filename: geomacro-live-payments-api-openapi.yml
  format: yaml
  label: Geomacro Payments API
  slug: geomacro-live-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-payments-api-openapi.yml
- filename: geomacro-live-risk-stream-api-openapi.yml
  format: yaml
  label: Geomacro Risk Stream API
  slug: geomacro-live-risk-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geomacro-live/openapi/geomacro-live-risk-stream-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: geomacro.live
  spf: true
hosts:
- cert_expires: Feb 21 06:21:38 2027 GMT
  host: geomacro.live
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Geomacro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geomacro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Geomacro
provider_slug: geomacro-live
slug: geomacro-live-domain-security
source_filename: geomacro-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geomacro.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:21:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: geomacro.live\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geomacro-live/security/geomacro-live-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Geopolitics
- Macroeconomics
- Critical Minerals
- Risk Intelligence
---
