---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mantrabio.com
  spf: false
hosts:
- cert_expires: Jan 28 13:21:29 2027 GMT
  host: www.mantrabio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mantrabio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mantrabio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Mantrabio
provider_slug: mantrabio
slug: mantrabio-domain-security
source_filename: mantrabio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mantrabio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:21:29 2027 GMT\n  hsts: false\ndomains:\n- domain: mantrabio.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mantrabio/security/mantrabio-domain-security.yml
summary_line: TLSv1.3
tags:
- Biotechnology
- Molecular Nanotechnology
- Translational Research
- Biomedical Innovation
- Research Services
---
