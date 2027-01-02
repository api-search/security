---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quadrata.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 23:32:16 2027 GMT
  host: quadrata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.quadrata.com
  https: false
  https_record:
    present: false
- host: prod.quadrata.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quadrata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quadrata, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Quadrata
provider_slug: quadrata
slug: quadrata-domain-security
source_filename: quadrata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quadrata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:32:16 2027 GMT\n  hsts: false\n- host: docs.quadrata.com\n  https_record:\n    present: false\n  https: false\n- host: prod.quadrata.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: quadrata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quadrata/security/quadrata-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Web3
- Identity
- Digital Identity
- KYC
- KYB
- AML
- Compliance
- Wallet Screening
- Blockchain
- Decentralized Identity
---
