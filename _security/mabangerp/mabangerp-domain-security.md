---
description: ''
domains:
- bimi: false
  caa:
  - 6fdfd1802bb84e3fbd8c860288b0efc3.zga.globalconnetct.com.
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: mabangerp.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 21 01:48:07 2027 GMT
  host: www.mabangerp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 马帮ERP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 马帮ERP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 马帮ERP
provider_slug: mabangerp
slug: mabangerp-domain-security
source_filename: mabangerp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mabangerp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 01:48:07 2027 GMT\n  hsts: false\ndomains:\n- domain: mabangerp.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 6fdfd1802bb84e3fbd8c860288b0efc3.zga.globalconnetct.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mabangerp/security/mabangerp-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- E-Commerce
- ERP
- Logistics
- Supply Chain
- Cross-Border
---
