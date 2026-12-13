---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: whatsthatmodel.com
  spf: true
hosts:
- cert_expires: Jan  5 11:59:08 2027 GMT
  host: whatsthatmodel.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: What’s That Model Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for What’s That Model, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: What’s That Model
provider_slug: whatsthatmodel-com
slug: whatsthatmodel-com-domain-security
source_filename: whatsthatmodel-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatsthatmodel.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 11:59:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: whatsthatmodel.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatsthatmodel-com/security/whatsthatmodel-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Artificial Intelligence
- Generative Media
- Model Comparison
- Affiliate Disclosure
---
