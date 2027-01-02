---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: realqmarkets.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neptunefi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - globalsign
  - microsoft
hosts:
- cert_expires: Jun  9 21:26:04 2027 GMT
  host: realqmarkets.com
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 06:52:00 2027 GMT
  host: neptunefi.com
  hsts: true
  hsts_max_age: 1000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Neptune Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neptune Networks, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neptune Networks
provider_slug: neptune-networks
slug: neptune-networks-domain-security
source_filename: neptune-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realqmarkets.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 21:26:04 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\n- host: neptunefi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 06:52:00 2027 GMT\n  hsts: true\n  hsts_max_age: 1000\ndomains:\n- domain: realqmarkets.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: neptunefi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - globalsign\n\
  \  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neptune-networks/security/neptune-networks-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fixed Income
- Capital Markets
- Fintech
- Market Data
- Pre-Trade
- Bonds
- Liquidity
---
