---
api_specs:
- filename: sentiscale-app-fear-greed-api-openapi.yml
  format: yaml
  label: Sentiscale Fear & Greed Index API Fear & Greed API
  slug: sentiscale-app-fear-greed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sentiscale-app/openapi/sentiscale-app-fear-greed-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: sentiscale.app
  spf: true
hosts:
- cert_expires: Jan 21 09:07:01 2027 GMT
  host: sentiscale.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sentiscale Fear & Greed Index API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sentiscale Fear & Greed Index API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sentiscale Fear & Greed Index API
provider_slug: sentiscale-app
slug: sentiscale-app-domain-security
source_filename: sentiscale-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sentiscale.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 09:07:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sentiscale.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sentiscale-app/security/sentiscale-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sentiment
- Finance
- Free
---
