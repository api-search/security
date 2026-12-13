---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: yz-cpa.com
  spf: true
hosts:
- cert_expires: Jan  1 10:52:35 2027 GMT
  host: yz-cpa.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: YZ CPA LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for YZ CPA LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: YZ CPA LLC
provider_slug: yz-cpa-com
slug: yz-cpa-com-domain-security
source_filename: yz-cpa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yz-cpa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 10:52:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: yz-cpa.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yz-cpa-com/security/yz-cpa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Tax Preparation
- Bilingual Services
- Cross‑Border Tax
- Small Business Accounting
- Individual Tax
- Remote Tax Services
---
