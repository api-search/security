---
api_specs:
- filename: tradeti-me-exchanges-api-openapi.yml
  format: yaml
  label: Trade Time Exchanges API
  slug: tradeti-me-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-exchanges-api-openapi.yml
- filename: tradeti-me-health-api-openapi.yml
  format: yaml
  label: Trade Time Health API
  slug: tradeti-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-health-api-openapi.yml
- filename: tradeti-me-status-api-openapi.yml
  format: yaml
  label: Trade Time Status API
  slug: tradeti-me-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeti-me/openapi/tradeti-me-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tradeti.me
  spf: true
hosts:
- cert_expires: Jan 28 13:15:59 2027 GMT
  host: tradeti.me
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trade Time Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trade Time, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trade Time
provider_slug: tradeti-me
slug: tradeti-me-domain-security
source_filename: tradeti-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradeti.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradeti.me\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradeti-me/security/tradeti-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Markets
- Open Source
- Free
- Timezone
---
