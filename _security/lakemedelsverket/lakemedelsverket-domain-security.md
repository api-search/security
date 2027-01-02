---
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "telia.com"
  - 0 iodef "mailto:tech@mpa.se"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issue "telia.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lakemedelsverket.se
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 03:11:24 2027 GMT
  host: www.lakemedelsverket.se
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lakemedelsverket (Swedish Medical Products Agency) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lakemedelsverket (Swedish Medical Products Agency), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lakemedelsverket (Swedish Medical Products Agency)
provider_slug: lakemedelsverket
slug: lakemedelsverket-domain-security
source_filename: lakemedelsverket-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lakemedelsverket.se\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:11:24 2027 GMT\n  hsts: false\ndomains:\n- domain: lakemedelsverket.se\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"telia.com\"\n  - 0 iodef \"mailto:tech@mpa.se\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"telia.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lakemedelsverket/security/lakemedelsverket-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Government
- Health
- Sweden
- Pharmaceuticals
- Regulations
---
