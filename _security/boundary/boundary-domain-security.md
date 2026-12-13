---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: boundarycreative.co.uk
  spf: true
hosts:
- cert_expires: Feb 26 18:10:58 2027 GMT
  host: boundarycreative.co.uk
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Boundary Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Boundary, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Boundary
provider_slug: boundary
slug: boundary-domain-security
source_filename: boundary-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boundarycreative.co.uk\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 18:10:58 2027 GMT\n  hsts: false\ndomains:\n- domain: boundarycreative.co.uk\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/boundary/security/boundary-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
