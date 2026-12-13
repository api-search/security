---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: pnltoolkit.com
  spf: true
hosts:
- cert_expires: Jan 10 21:39:21 2027 GMT
  host: pnltoolkit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PNL Toolkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PNL Toolkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PNL Toolkit
provider_slug: pnltoolkit-com
slug: pnltoolkit-com-domain-security
source_filename: pnltoolkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pnltoolkit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 21:39:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pnltoolkit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pnltoolkit-com/security/pnltoolkit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Finance
- Calculator
- Investment
- Trading
- Web App
---
