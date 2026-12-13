---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: greatexpectations.io
  spf: true
hosts:
- cert_expires: Jan  6 07:14:19 2027 GMT
  host: greatexpectations.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Great Expectations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Great Expectations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Great Expectations
provider_slug: great-expectations
slug: great-expectations-domain-security
source_filename: great-expectations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greatexpectations.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 07:14:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: greatexpectations.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/great-expectations/security/great-expectations-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Quality
- Open Source
- Python
- Data Engineering
- Validation
---
