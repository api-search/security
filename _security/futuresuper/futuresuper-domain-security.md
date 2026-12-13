---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: futuresuper.com.au
  spf: true
hosts:
- cert_expires: Jan 31 19:56:06 2027 GMT
  host: www.futuresuper.com.au
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Futuresuper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Futuresuper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Futuresuper
provider_slug: futuresuper
slug: futuresuper-domain-security
source_filename: futuresuper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.futuresuper.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:56:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: futuresuper.com.au\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/futuresuper/security/futuresuper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Superannuation
- Sustainable Investing
- Australia
- Retirement
---
