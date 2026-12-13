---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: cropay.com
  spf: true
hosts:
- cert_expires: Jan 20 05:38:51 2027 GMT
  host: cropay.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cropay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cropay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Cropay
provider_slug: cropay-com
slug: cropay-com-domain-security
source_filename: cropay-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cropay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 05:38:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cropay.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cropay-com/security/cropay-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Fintech
- International
---
