---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: ngenebio.com
  spf: true
hosts:
- cert_expires: Apr 30 23:59:59 2027 GMT
  host: www.ngenebio.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ngenebio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ngenebio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Ngenebio
provider_slug: ngenebio
slug: ngenebio-domain-security
source_filename: ngenebio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ngenebio.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 30 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: ngenebio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ngenebio/security/ngenebio-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Biotechnology
- NGS
- Diagnostics
- Precision Medicine
---
