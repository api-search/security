---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: hanger.com
  spf: true
hosts:
- cert_expires: Mar 10 03:24:06 2027 GMT
  host: corporate.hanger.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Corporate Hanger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corporate Hanger, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Corporate Hanger
provider_slug: corporate-hanger
slug: corporate-hanger-domain-security
source_filename: corporate-hanger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corporate.hanger.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:24:06 2027 GMT\n  hsts: false\ndomains:\n- domain: hanger.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corporate-hanger/security/corporate-hanger-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Orthotics
- Prosthetics
- Medical Devices
- Innovation
- Company
---
