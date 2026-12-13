---
api_specs:
- filename: watchgoose-com-management-api-v3-api-openapi.yml
  format: yaml
  label: Watchgoose Management API v3 API
  slug: watchgoose-com-management-api-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-management-api-v3-api-openapi.yml
- filename: watchgoose-com-pinging-api-api-openapi.yml
  format: yaml
  label: Watchgoose Pinging API
  slug: watchgoose-com-pinging-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/watchgoose-com/openapi/watchgoose-com-pinging-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-28'
    index:
    - alpn:
      - h3
      - h2
      target: watchgoose.com
    published: true
  dnssec: true
  domain: watchgoose.com
  spf: true
hosts:
- cert_expires: Jan  5 23:27:45 2027 GMT
  host: watchgoose.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Watchgoose Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Watchgoose, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Watchgoose
provider_slug: watchgoose-com
slug: watchgoose-com-domain-security
source_filename: watchgoose-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: watchgoose.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 23:27:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: watchgoose.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: true\n    index:\n    - target: watchgoose.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/watchgoose-com/security/watchgoose-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cron Monitoring
- Backup Monitoring
- Scheduled Tasks
---
