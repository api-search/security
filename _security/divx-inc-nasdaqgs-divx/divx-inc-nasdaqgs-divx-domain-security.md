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
  domain: divx.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 20 15:21:56 2027 GMT
  host: www.divx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DivX, Inc. (NasdaqGS:DIVX) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DivX, Inc. (NasdaqGS:DIVX), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DivX, Inc. (NasdaqGS:DIVX)
provider_slug: divx-inc-nasdaqgs-divx
slug: divx-inc-nasdaqgs-divx-domain-security
source_filename: divx-inc-nasdaqgs-divx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.divx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:21:56 2027 GMT\n  hsts: false\ndomains:\n- domain: divx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/divx-inc-nasdaqgs-divx/security/divx-inc-nasdaqgs-divx-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Video
- Codec
- Media
- Streaming
- Software
---
