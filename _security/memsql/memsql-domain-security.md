---
api_specs:
- filename: memsql-openapi-generated.yml
  format: yaml
  label: SingleStore (MemSQL) API
  slug: memsql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memsql/openapi/_ae-authored/memsql-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
hosts:
- cert_expires: Feb 11 00:32:30 2027 GMT
  host: forgeglobal.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SingleStore (MemSQL) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingleStore (MemSQL), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SingleStore (MemSQL)
provider_slug: memsql
slug: memsql-domain-security
source_filename: memsql-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:32:30 2027 GMT\n  hsts: null\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/memsql/security/memsql-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Database
- Cloud
- Data Platform
- Artificial Intelligence
- Analytics
---
