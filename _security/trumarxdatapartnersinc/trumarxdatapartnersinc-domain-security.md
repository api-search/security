---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trumarx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  4 06:49:44 2027 GMT
  host: trumarx.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TruMarx Data Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TruMarx Data Partners, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TruMarx Data Partners
provider_slug: trumarxdatapartnersinc
slug: trumarxdatapartnersinc-domain-security
source_filename: trumarxdatapartnersinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trumarx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 06:49:44 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: trumarx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trumarxdatapartnersinc/security/trumarxdatapartnersinc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Commodities
- Natural Gas
- LNG
- Biomethane
- Carbon Credits
- Marketplace
- ESG
- Methane
- Trading
---
