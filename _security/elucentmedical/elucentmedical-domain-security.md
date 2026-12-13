---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: elucent.com
  spf: true
hosts:
- cert_expires: Jan  4 20:22:14 2027 GMT
  host: elucent.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elucentmedical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elucentmedical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elucentmedical
provider_slug: elucentmedical
slug: elucentmedical-domain-security
source_filename: elucentmedical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elucent.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  4 20:22:14 2027 GMT\n  hsts: false\ndomains:\n- domain: elucent.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elucentmedical/security/elucentmedical-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Medical
- Surgical
- Technology
- Healthcare
---
