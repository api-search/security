---
api_specs:
- filename: fd-odds-api-api-openapi.json
  format: json
  label: FD Odds API API
  slug: fd-odds-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fd-odds-api/openapi/_original/fd-odds-api-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: fdoddsapi.com
  spf: true
hosts:
- cert_expires: Mar 10 12:09:02 2027 GMT
  host: fdoddsapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FD Odds API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FD Odds API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FD Odds API
provider_slug: fd-odds-api
slug: fd-odds-api-domain-security
source_filename: fd-odds-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fdoddsapi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 12:09:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fdoddsapi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fd-odds-api/security/fd-odds-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Odds
- Sportsbook
- FanDuel
---
