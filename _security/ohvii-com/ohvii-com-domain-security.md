---
description: ''
domains:
- bimi: false
  caa:
  - 5x276zui.up.railway.app.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: ohvii.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 00:50:50 2027 GMT
  host: ohvii.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.ohvii.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ohvii-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ohvii-com, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ohvii-com
provider_slug: ohvii-com
slug: ohvii-com-domain-security
source_filename: ohvii-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ohvii.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 00:50:50 2027 GMT\n  hsts: null\n- host: api.ohvii.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ohvii.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 5x276zui.up.railway.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ohvii-com/security/ohvii-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
