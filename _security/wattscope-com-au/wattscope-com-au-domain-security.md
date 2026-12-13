---
description: ''
domains:
- caa:
  - 0 issue "starfieldtech.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "ssl.com"
  - 0 issue "pki.goog"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wattscope.com.au
  spf: true
hosts:
- cert_expires: Mar 10 06:30:52 2027 GMT
  host: wattscope.com.au
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WattScope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WattScope, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WattScope
provider_slug: wattscope-com-au
slug: wattscope-com-au-domain-security
source_filename: wattscope-com-au-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wattscope.com.au\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 06:30:52 2027 GMT\n  hsts: null\ndomains:\n- domain: wattscope.com.au\n  dnssec: false\n  caa:\n  - 0 issue \"starfieldtech.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattscope-com-au/security/wattscope-com-au-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Sustainability
- Carbon Footprint
- Analytics
---
