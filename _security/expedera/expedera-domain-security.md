---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: expedera.com
  spf: true
hosts:
- cert_expires: Jan 10 18:15:12 2027 GMT
  host: www.expedera.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Expedera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Expedera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Expedera
provider_slug: expedera
slug: expedera-domain-security
source_filename: expedera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.expedera.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 18:15:12 2027 GMT\n  hsts: false\ndomains:\n- domain: expedera.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/expedera/security/expedera-domain-security.yml
summary_line: TLSv1.3
tags:
- Inference
- Neural Processor
- NPU IP
- Edge AI
- Automotive AI
- Data Center AI
- Mobile AI
- Industrial AI
---
