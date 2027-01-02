---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: novapay.com
  spf: false
hosts:
- cert_expires: Mar  3 13:46:52 2027 GMT
  host: novapay.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Novapay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Novapay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Novapay
provider_slug: novapay
slug: novapay-domain-security
source_filename: novapay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: novapay.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:46:52 2027 GMT\n  hsts: false\ndomains:\n- domain: novapay.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/novapay/security/novapay-domain-security.yml
summary_line: TLSv1.3
tags:
- Fintech
- Payments
- Europe
- Digital Banking
- B2B
---
