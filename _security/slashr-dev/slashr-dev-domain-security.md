---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slashr.dev
  spf: false
hosts:
- cert_expires: Feb  6 18:13:14 2027 GMT
  host: slashr.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Slashr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slashr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Slashr
provider_slug: slashr-dev
slug: slashr-dev-domain-security
source_filename: slashr-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slashr.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 18:13:14 2027 GMT\n  hsts: false\ndomains:\n- domain: slashr.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slashr-dev/security/slashr-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- Risk Management
- Validator
- Monitoring
---
