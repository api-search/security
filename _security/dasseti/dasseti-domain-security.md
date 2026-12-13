---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: dasseti.com
  spf: true
hosts:
- cert_expires: Feb 23 15:05:09 2027 GMT
  host: www.dasseti.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dasseti Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dasseti, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dasseti
provider_slug: dasseti
slug: dasseti-domain-security
source_filename: dasseti-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dasseti.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 15:05:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dasseti.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dasseti/security/dasseti-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Due Diligence
- RFP
- ESG Data
- Investment Management
- Asset Management
- Private Equity
- Fund of Funds
- Hedge Funds
---
