---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdf-redaction.com
  spf: true
hosts:
- cert_expires: Jan 23 12:34:45 2027 GMT
  host: pdf-redaction.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Private AI PDF Redaction Tool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Private AI PDF Redaction Tool, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Private AI PDF Redaction Tool
provider_slug: pdf-redaction-com
slug: pdf-redaction-com-domain-security
source_filename: pdf-redaction-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdf-redaction.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:34:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdf-redaction.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf-redaction-com/security/pdf-redaction-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- PDF
- Redaction
- Privacy
---
