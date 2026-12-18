---
description: ''
domains:
- caa:
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: domu.ai
  spf: true
hosts:
- cert_expires: Feb 12 22:13:24 2027 GMT
  host: www.domu.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Domu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Domu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Domu
provider_slug: domu-technology-inc
slug: domu-technology-inc-domain-security
source_filename: domu-technology-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.domu.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 22:13:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: domu.ai\n  dnssec: false\n  caa:\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/domu-technology-inc/security/domu-technology-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Collections
- Financial Services
- Compliance
- Fintech
- Y Combinator
---
