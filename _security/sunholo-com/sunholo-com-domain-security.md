---
api_specs:
- filename: sunholo-com-openapi-generated.yml
  format: yaml
  label: Holosun ApS API
  slug: sunholo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sunholo-com/openapi/_ae-authored/sunholo-com-openapi-generated.yml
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
  domain: sunholo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 07:38:51 2027 GMT
  host: sunholo.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 01:43:20 2027 GMT
  host: dev.sunholo.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Holosun ApS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Holosun ApS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Holosun ApS
provider_slug: sunholo-com
slug: sunholo-com-domain-security
source_filename: sunholo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunholo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 07:38:51 2027 GMT\n  hsts: false\n- host: dev.sunholo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:43:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: sunholo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunholo-com/security/sunholo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Platform
- Engineering
- Document Processing
- Legal Tech
---
