---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: snag.ac
  spf: true
hosts:
- cert_expires: Feb 15 05:57:19 2027 GMT
  host: snag.ac
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Snag Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snag, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Snag
provider_slug: snag-ac
slug: snag-ac-domain-security
source_filename: snag-ac-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snag.ac\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:57:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: snag.ac\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snag-ac/security/snag-ac-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Bug Capture
- Developer Tools
- Artificial Intelligence
- Software-as-a-Service
---
