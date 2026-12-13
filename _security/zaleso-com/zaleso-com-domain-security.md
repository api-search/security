---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zaleso.com
  spf: true
hosts:
- cert_expires: Feb 15 21:03:03 2027 GMT
  host: zaleso.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zaleso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zaleso, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zaleso
provider_slug: zaleso-com
slug: zaleso-com-domain-security
source_filename: zaleso-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zaleso.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:03:03 2027 GMT\n  hsts: false\ndomains:\n- domain: zaleso.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zaleso-com/security/zaleso-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Business
- Tools
- Invoicing
- Tax
- PDF
---
