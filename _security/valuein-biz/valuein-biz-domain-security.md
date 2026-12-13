---
api_specs:
- filename: valuein-biz-mpp-api-openapi.yml
  format: yaml
  label: Valuein Mpp API
  slug: valuein-biz-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuein-biz/openapi/valuein-biz-mpp-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: valuein.biz
  spf: true
hosts:
- cert_expires: Feb 24 06:06:57 2027 GMT
  host: valuein.biz
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Valuein Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Valuein, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Valuein
provider_slug: valuein-biz
slug: valuein-biz-domain-security
source_filename: valuein-biz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: valuein.biz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 06:06:57 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: valuein.biz\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/valuein-biz/security/valuein-biz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- SEC Data
- point‑in‑time fundamentals
- Financial Data API
- AI Agents
- Investment Research
---
