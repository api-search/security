---
api_specs:
- filename: donolink-activity-api-openapi.yml
  format: yaml
  label: DonoLink Activity API
  slug: donolink-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-activity-api-openapi.yml
- filename: donolink-alerts-api-openapi.yml
  format: yaml
  label: DonoLink Alerts API
  slug: donolink-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-alerts-api-openapi.yml
- filename: donolink-bot-api-openapi.yml
  format: yaml
  label: DonoLink Bot API
  slug: donolink-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-bot-api-openapi.yml
- filename: donolink-me-api-openapi.yml
  format: yaml
  label: DonoLink Me API
  slug: donolink-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-me-api-openapi.yml
- filename: donolink-stats-api-openapi.yml
  format: yaml
  label: DonoLink Stats API
  slug: donolink-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/donolink/openapi/donolink-stats-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: donolink.eu
  spf: true
hosts:
- cert_expires: Feb  2 06:37:27 2027 GMT
  host: donolink.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DonoLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DonoLink, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DonoLink
provider_slug: donolink
slug: donolink-domain-security
source_filename: donolink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: donolink.eu\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 06:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: donolink.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/donolink/security/donolink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Streaming
- Donations
- Europe
---
