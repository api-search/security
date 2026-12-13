---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: fareastone.com
  spf: true
hosts:
- cert_expires: Feb  7 16:25:00 2027 GMT
  host: www.fareastone.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FarEasTone Telecom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FarEasTone Telecom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FarEasTone Telecom
provider_slug: fareastone-telecom
slug: fareastone-telecom-domain-security
source_filename: fareastone-telecom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fareastone.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 16:25:00 2027 GMT\n  hsts: false\ndomains:\n- domain: fareastone.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fareastone-telecom/security/fareastone-telecom-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
