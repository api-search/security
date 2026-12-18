---
description: ''
domains:
- caa:
  - 0 issue "amazon.com"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: edexia.com
  spf: true
hosts:
- cert_expires: Jan 19 05:56:59 2027 GMT
  host: www.edexia.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Edexia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Edexia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Edexia
provider_slug: edexia
slug: edexia-domain-security
source_filename: edexia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.edexia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:56:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: edexia.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edexia/security/edexia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Education
- EdTech
- Artificial Intelligence
- Assessment
- Grading
- Teaching
- Schools
---
