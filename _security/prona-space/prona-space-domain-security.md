---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prona.space
  spf: true
hosts:
- cert_expires: Dec 29 15:19:33 2026 GMT
  host: prona.space
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prona Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prona, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Prona
provider_slug: prona-space
slug: prona-space-domain-security
source_filename: prona-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prona.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 15:19:33 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prona.space\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prona-space/security/prona-space-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
