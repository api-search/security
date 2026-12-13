---
description: ''
domains:
- caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "twca.com.tw"
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kkday.com
  spf: true
hosts:
- cert_expires: Feb 26 11:08:59 2027 GMT
  host: www.kkday.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: KKday Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KKday, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: KKday
provider_slug: kkday
slug: kkday-domain-security
source_filename: kkday-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kkday.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:08:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kkday.com\n  dnssec: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"twca.com.tw\"\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kkday/security/kkday-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Attractions
- Tours
- Transport
- eSIM
- Accommodation
- Food & Dining
- Shopping
---
