---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: associatedmaterials.com
  spf: true
hosts:
- cert_expires: Jan 29 22:41:56 2027 GMT
  host: associatedmaterials.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Associated Materials Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Associated Materials, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Associated Materials
provider_slug: associatedmaterials
slug: associatedmaterials-domain-security
source_filename: associatedmaterials-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: associatedmaterials.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:41:56 2027 GMT\n  hsts: false\ndomains:\n- domain: associatedmaterials.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/associatedmaterials/security/associatedmaterials-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Building Products
- Manufacturing
- Windows
- Siding
- Construction
- Home Improvement
---
