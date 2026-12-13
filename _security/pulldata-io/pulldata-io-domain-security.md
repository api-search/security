---
api_specs:
- filename: pulldata-io-openapi-generated.yml
  format: yaml
  label: Pulldata API
  slug: pulldata-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulldata-io/openapi/_ae-authored/pulldata-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pulldata.io
  spf: true
hosts:
- cert_expires: Feb  7 06:45:16 2027 GMT
  host: pulldata.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pulldata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pulldata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pulldata
provider_slug: pulldata-io
slug: pulldata-io-domain-security
source_filename: pulldata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulldata.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:45:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pulldata.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pulldata-io/security/pulldata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Extraction
- No-Code
- Lead Generation
- Web Scraping
---
