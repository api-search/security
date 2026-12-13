---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: theaimeters.com
  spf: true
hosts:
- cert_expires: Jan 10 07:11:49 2027 GMT
  host: theaimeters.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TheAIMeters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheAIMeters, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: TheAIMeters
provider_slug: theaimeters-com
slug: theaimeters-com-domain-security
source_filename: theaimeters-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theaimeters.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 07:11:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: theaimeters.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theaimeters-com/security/theaimeters-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- AI Impact
- AI Infrastructure
- Public Data Estimates
---
