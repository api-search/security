---
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issuewild ";"
  - 0 issuewild "sectigo.com"
  - 0 iodef "mailto:itoperations@netwealth.com.au"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: netwealth.com.au
  spf: true
hosts:
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: www.netwealth.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Netwealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netwealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Netwealth
provider_slug: netwealth
slug: netwealth-domain-security
source_filename: netwealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.netwealth.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: netwealth.com.au\n  dnssec: true\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \";\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 iodef \"mailto:itoperations@netwealth.com.au\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netwealth/security/netwealth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Wealth Management
- Superannuation
- Investment Platform
- Australia
- Financial Services
---
