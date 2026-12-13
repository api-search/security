---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sense2.com.au
  spf: true
hosts:
- cert_expires: Feb 14 18:41:14 2027 GMT
  host: sense2.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sense2 Pty Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sense2 Pty Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sense2 Pty Ltd
provider_slug: sense2-com-au
slug: sense2-com-au-domain-security
source_filename: sense2-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sense2.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:41:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sense2.com.au\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sense2-com-au/security/sense2-com-au-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Promotional Products
- Corporate Gifts
- Australian Business
- E-Commerce
---
