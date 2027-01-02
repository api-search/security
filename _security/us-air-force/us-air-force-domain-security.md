---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: af.mil
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 14:49:15 2027 GMT
  host: www.af.mil
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: www.data.af.mil
  https: false
  https_record:
    present: false
- host: www.dafcio.af.mil
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: US Air Force Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US Air Force, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US Air Force
provider_slug: us-air-force
slug: us-air-force-domain-security
source_filename: us-air-force-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.af.mil\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:49:15 2027 GMT\n  hsts: null\n- host: www.data.af.mil\n  https_record:\n    present: false\n  https: false\n- host: www.dafcio.af.mil\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: af.mil\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-air-force/security/us-air-force-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Air Force
- Federal Government
- Military
- Defense
- Open Data
- Government API
---
