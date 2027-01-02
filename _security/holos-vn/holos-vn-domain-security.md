---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: holos.vn
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:09:42 2027 GMT
  host: holos.vn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trợ lý luyện thi kỳ thi đánh giá năng lực quốc gia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trợ lý luyện thi kỳ thi đánh giá năng lực quốc gia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Trợ lý luyện thi kỳ thi đánh giá năng lực quốc gia
provider_slug: holos-vn
slug: holos-vn-domain-security
source_filename: holos-vn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: holos.vn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:09:42 2027 GMT\n  hsts: false\ndomains:\n- domain: holos.vn\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holos-vn/security/holos-vn-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Education
- Technology
- Vietnam
- Community
- Software
---
