---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: heytelo.com
  spf: true
hosts:
- cert_expires: Feb  3 16:55:49 2027 GMT
  host: www.heytelo.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hey Telo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hey Telo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hey Telo
provider_slug: hey-telo
slug: hey-telo-domain-security
source_filename: hey-telo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heytelo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:55:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: heytelo.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hey-telo/security/hey-telo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice AI
- Telephony
- Trade
- Field Service Management
- Germany
---
