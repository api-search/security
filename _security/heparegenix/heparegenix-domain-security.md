---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: heparegenix.com
  spf: true
hosts:
- cert_expires: Feb 19 11:41:17 2027 GMT
  host: www.heparegenix.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HepaRegeniX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HepaRegeniX, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: HepaRegeniX
provider_slug: heparegenix
slug: heparegenix-domain-security
source_filename: heparegenix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heparegenix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 11:41:17 2027 GMT\n  hsts: false\ndomains:\n- domain: heparegenix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heparegenix/security/heparegenix-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Liver Disease
- Clinical Trials
- Small Molecule
---
