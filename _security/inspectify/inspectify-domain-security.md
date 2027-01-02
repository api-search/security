---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inspectify.com
  spf: true
hosts:
- cert_expires: Jan 29 09:49:38 2027 GMT
  host: www.inspectify.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Inspectify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Inspectify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Inspectify
provider_slug: inspectify
slug: inspectify-domain-security
source_filename: inspectify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inspectify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 09:49:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: inspectify.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inspectify/security/inspectify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Inspection Services
- Valuation Services
- Real Estate
- Property Management
- Commercial Cost Segregation
- Insurance
- Home Energy Reports
- Rehab Tool
---
