---
api_specs:
- filename: serqo-openapi-generated.yml
  format: yaml
  label: Serqo API
  slug: serqo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serqo/openapi/_ae-authored/serqo-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: serqo.io
  spf: true
hosts:
- cert_expires: Jan 19 00:31:28 2027 GMT
  host: serqo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Serqo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Serqo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Serqo
provider_slug: serqo
slug: serqo-domain-security
source_filename: serqo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serqo.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:31:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: serqo.io\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serqo/security/serqo-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Search
- SERP
- Google
- Bing
---
