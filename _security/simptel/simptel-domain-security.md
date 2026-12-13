---
api_specs:
- filename: simptel-openapi-generated.yml
  format: yaml
  label: Simptel API
  slug: simptel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simptel/openapi/_ae-authored/simptel-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: simptel.com
  spf: true
hosts:
- cert_expires: Feb  4 14:11:12 2027 GMT
  host: www.simptel.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Simptel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simptel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Simptel
provider_slug: simptel
slug: simptel-domain-security
source_filename: simptel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.simptel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:11:12 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: simptel.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simptel/security/simptel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Identity
- Authentication
- Authorization
- Secure Communication
- Data Federation
- Access Control
- PKI Management
---
