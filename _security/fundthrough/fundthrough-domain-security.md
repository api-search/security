---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: fundthrough.com
  spf: true
hosts:
- cert_expires: Feb 10 00:56:31 2027 GMT
  host: www.fundthrough.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fundthrough Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fundthrough, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Fundthrough
provider_slug: fundthrough
slug: fundthrough-domain-security
source_filename: fundthrough-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fundthrough.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:56:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fundthrough.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fundthrough/security/fundthrough-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Invoice Factoring
- Invoice Financing
- Cash Flow
- Small Business
- Financing
- AI Platform
- Accounting Integration
---
