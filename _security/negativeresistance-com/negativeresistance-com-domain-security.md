---
api_specs:
- filename: negativeresistance-com-hope-api-openapi.yml
  format: yaml
  label: Negative Resistance Hope API
  slug: negativeresistance-com-hope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeresistance-com/openapi/negativeresistance-com-hope-api-openapi.yml
- filename: negativeresistance-com-mind-api-openapi.yml
  format: yaml
  label: Negative Resistance Mind API
  slug: negativeresistance-com-mind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/negativeresistance-com/openapi/negativeresistance-com-mind-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: negativeresistance.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abacusai.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 16:16:20 2027 GMT
  host: negativeresistance.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 03:15:56 2027 GMT
  host: last-economy-wire-3dmp15.abacusai.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Negative Resistance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Negative Resistance, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Negative Resistance
provider_slug: negativeresistance-com
slug: negativeresistance-com-domain-security
source_filename: negativeresistance-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: negativeresistance.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 16:16:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: last-economy-wire-3dmp15.abacusai.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:15:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: negativeresistance.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: abacusai.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/negativeresistance-com/security/negativeresistance-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Intelligence
- Signals
- Funding
- Infrastructure
- Medical Research
---
