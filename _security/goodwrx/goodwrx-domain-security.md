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
  domain: goodwrx.com
  spf: true
hosts:
- cert_expires: Dec 20 19:06:00 2026 GMT
  host: goodwrx.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Goodwrx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Goodwrx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Goodwrx
provider_slug: goodwrx
slug: goodwrx-domain-security
source_filename: goodwrx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goodwrx.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Dec 20 19:06:00 2026 GMT\n  hsts: false\ndomains:\n- domain: goodwrx.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goodwrx/security/goodwrx-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Staffing
- Workforce
- On-Demand
- Software-as-a-Service
- Human Resources
- Platform
---
