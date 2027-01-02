---
api_specs:
- filename: hellosafe-conversion-api-openapi.yml
  format: yaml
  label: HelloSafe Conversion API
  slug: hellosafe-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hellosafe/openapi/hellosafe-conversion-api-openapi.yml
- filename: hellosafe-links-api-openapi.yml
  format: yaml
  label: HelloSafe Links API
  slug: hellosafe-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hellosafe/openapi/hellosafe-links-api-openapi.yml
- filename: hellosafe-quotes-api-openapi.yml
  format: yaml
  label: HelloSafe Quotes API
  slug: hellosafe-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hellosafe/openapi/hellosafe-quotes-api-openapi.yml
- filename: hellosafe-coach-api-openapi.yml
  format: yaml
  label: HelloSafe Coach API
  slug: hellosafe-coach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hellosafe/openapi/hellosafe-coach-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hellosafe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - facebook
  - google
  - stripe
hosts:
- cert_expires: Mar  8 14:30:03 2027 GMT
  host: hellosafe.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 12:19:33 2027 GMT
  host: atlas.hellosafe.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: HelloSafe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HelloSafe, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: HelloSafe
provider_slug: hellosafe
slug: hellosafe-domain-security
source_filename: hellosafe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hellosafe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:30:03 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: atlas.hellosafe.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: hellosafe.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hellosafe/security/hellosafe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel Insurance
- Insurance Distribution
- Pricing
- Travel
---
