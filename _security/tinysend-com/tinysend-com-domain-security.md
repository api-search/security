---
api_specs:
- filename: tinysend-com-v1-openapi.json
  format: json
  label: tinysend API V1 API
  slug: tinysend-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinysend-com/openapi/_original/tinysend-com-v1-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tinysend.com
  spf: true
hosts:
- cert_expires: Jan  3 19:33:31 2027 GMT
  host: tinysend.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tinysend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tinysend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tinysend
provider_slug: tinysend-com
slug: tinysend-com-domain-security
source_filename: tinysend-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tinysend.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 19:33:31 2027 GMT\n  hsts: false\ndomains:\n- domain: tinysend.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tinysend-com/security/tinysend-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Marketing
- Software-as-a-Service
- List Management
- Small Business
---
