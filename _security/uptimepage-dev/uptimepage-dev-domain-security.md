---
api_specs:
- filename: uptimepage-dev-openapi-generated.yml
  format: yaml
  label: Uptimepage API
  slug: uptimepage-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimepage-dev/openapi/_ae-authored/uptimepage-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uptimepage.dev
  spf: true
hosts:
- cert_expires: Feb 22 20:31:16 2027 GMT
  host: uptimepage.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Uptimepage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uptimepage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uptimepage
provider_slug: uptimepage-dev
slug: uptimepage-dev-domain-security
source_filename: uptimepage-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptimepage.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 20:31:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uptimepage.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptimepage-dev/security/uptimepage-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Status Pages
- Open Source
---
