---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: vastlint.org
  spf: true
hosts:
- cert_expires: Dec 30 11:34:40 2026 GMT
  host: vastlint.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VASTlint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VASTlint, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VASTlint
provider_slug: vastlint-org
slug: vastlint-org-domain-security
source_filename: vastlint-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vastlint.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 11:34:40 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vastlint.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vastlint-org/security/vastlint-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Video
- Advertising
- Validation
- Open Source
- Tools
---
