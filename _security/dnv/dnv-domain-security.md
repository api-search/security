---
api_specs:
- filename: dnv-certificates-api-openapi.yml
  format: yaml
  label: DNV Certificates API
  slug: dnv-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnv/openapi/dnv-certificates-api-openapi.yml
- filename: dnv-surveys-api-openapi.yml
  format: yaml
  label: DNV Surveys API
  slug: dnv-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnv/openapi/dnv-surveys-api-openapi.yml
- filename: dnv-vessels-api-openapi.yml
  format: yaml
  label: DNV Vessels API
  slug: dnv-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dnv/openapi/dnv-vessels-api-openapi.yml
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
  domain: dnv.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - facebook
  - google
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: veracity.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  3 13:46:30 2027 GMT
  host: www.dnv.com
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
- cert_expires: Apr  7 17:47:33 2027 GMT
  host: www.veracity.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 22 10:10:27 2027 GMT
  host: api.veracity.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DNV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DNV, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DNV
provider_slug: dnv
slug: dnv-domain-security
source_filename: dnv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dnv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.veracity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 17:47:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.veracity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 10:10:27 2027 GMT\n  hsts: null\ndomains:\n- domain: dnv.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: veracity.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dnv/security/dnv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Maritime
- Energy
- Classification
- Vessel
- Data Platform
---
