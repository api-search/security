---
api_specs:
- filename: datalogz-openapi-generated.yml
  format: yaml
  label: Datalogz API
  slug: datalogz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datalogz/openapi/_ae-authored/datalogz-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: datalogz.io
  spf: true
hosts:
- cert_expires: Jan 28 06:20:25 2027 GMT
  host: www.datalogz.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datalogz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datalogz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datalogz
provider_slug: datalogz
slug: datalogz-domain-security
source_filename: datalogz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datalogz.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 06:20:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: datalogz.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datalogz/security/datalogz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Analytics
- Artificial Intelligence
- Business Intelligence
---
