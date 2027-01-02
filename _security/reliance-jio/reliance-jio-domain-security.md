---
api_specs:
- filename: reliance-jio-jioeventscpaasplatform-api-openapi.yml
  format: yaml
  label: Reliance Jio Events Cpaas Platform API
  slug: reliance-jio-jioeventscpaasplatform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliance-jio/openapi/reliance-jio-jioeventscpaasplatform-api-openapi.yml
- filename: reliance-jio-jiomeetcpaasplatform-api-openapi.yml
  format: yaml
  label: Reliance Jio Meet Cpaas Platform API
  slug: reliance-jio-jiomeetcpaasplatform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reliance-jio/openapi/reliance-jio-jiomeetcpaasplatform-api-openapi.yml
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
  dnssec_validated: false
  domain: jio.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jiomeet.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  8 08:11:20 2027 GMT
  host: www.jio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 21 08:30:31 2027 GMT
  host: developer.jio.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 29 11:40:22 2027 GMT
  host: dev.jiomeet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Reliance Jio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reliance Jio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Reliance Jio
provider_slug: reliance-jio
slug: reliance-jio-domain-security
source_filename: reliance-jio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.jio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  8 08:11:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.jio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 08:30:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.jiomeet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 11:40:22 2027 GMT\n  hsts: false\ndomains:\n- domain: jio.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: jiomeet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reliance-jio/security/reliance-jio-domain-security.yml
summary_line: TLSv1.2 · HSTS · DNSSEC · DMARC
tags:
- Telecommunications
- India
- Mobile Network Operator
- Network APIs
- CAMARA
- Open Gateway
- SIM Swap
- Identity Verification
- CPaaS
- Messaging
- Voice
- IoT
- Broadband
- 5G
- BSS
- OSS
- Standards
- Video Conferencing
---
