---
api_specs:
- filename: kpler-lng-api-openapi.yml
  format: yaml
  label: Kpler LNG API
  slug: kpler-lng-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-lng-api-openapi.yml
- filename: kpler-aggregations-api-openapi.yml
  format: yaml
  label: Kpler Aggregations API
  slug: kpler-aggregations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-aggregations-api-openapi.yml
- filename: kpler-authentication-api-openapi.yml
  format: yaml
  label: Kpler Authentication API
  slug: kpler-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-authentication-api-openapi.yml
- filename: kpler-facts-api-openapi.yml
  format: yaml
  label: Kpler Facts API
  slug: kpler-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpler/openapi/kpler-facts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kpler.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Feb 15 21:46:14 2027 GMT
  host: www.kpler.com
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
- cert_expires: Feb 18 01:33:43 2027 GMT
  host: lng.dev.kpler.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: api-lng.kpler.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kpler Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kpler, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kpler
provider_slug: kpler
slug: kpler-domain-security
source_filename: kpler-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kpler.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 21:46:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: lng.dev.kpler.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:33:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-lng.kpler.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: kpler.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kpler/security/kpler-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Vessel Tracking
- Maritime
- Commodities
- Supply Chain
- AIS
- Trade Flows
- Shipping
- Energy
---
