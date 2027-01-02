---
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "entrust.net"
  - 0 issuewild "sectigo.com"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chsinc.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: www.chsinc.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CHS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CHS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CHS
provider_slug: chs
slug: chs-domain-security
source_filename: chs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.chsinc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: chsinc.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"entrust.net\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - cisco\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chs/security/chs-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agribusiness
- Agriculture
- Animal Nutrition
- Cenex
- Cooperative
- Crop Nutrients
- Crop Protection
- Energy
- Farmer-Owned
- Fortune 500
- Grain
- Lubricants
- Oilseeds
- Precision Agriculture
- Propane
- Refined Fuels
- Renewable Fuels
- Seed
---
