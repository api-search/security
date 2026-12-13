---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: umeh.top
  spf: true
hosts:
- cert_expires: Jan 17 14:37:46 2027 GMT
  host: umeh.top
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UMHelper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UMHelper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: UMHelper
provider_slug: umeh-top
slug: umeh-top-domain-security
source_filename: umeh-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: umeh.top\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 14:37:46 2027 GMT\n  hsts: false\ndomains:\n- domain: umeh.top\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/umeh-top/security/umeh-top-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Education
- Course Review
- Student Platform
- Macau
- Open Source
---
