---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: akazte.com
  spf: true
hosts:
- cert_expires: Jan  4 11:25:59 2027 GMT
  host: hello.akazte.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Akazte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akazte, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Akazte
provider_slug: akazte
slug: akazte-domain-security
source_filename: akazte-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hello.akazte.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 11:25:59 2027 GMT\n  hsts: false\ndomains:\n- domain: akazte.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akazte/security/akazte-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Payments
- Invoicing
- Saudi Arabia
- Tax Compliance
---
