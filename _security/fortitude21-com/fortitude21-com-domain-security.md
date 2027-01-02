---
api_specs:
- filename: fortitude21-com-adr-points-api-openapi.yml
  format: yaml
  label: Fortitude21 Adr Points API
  slug: fortitude21-com-adr-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-adr-points-api-openapi.yml
- filename: fortitude21-com-bund-size-api-openapi.yml
  format: yaml
  label: Fortitude21 Bund Size API
  slug: fortitude21-com-bund-size-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-bund-size-api-openapi.yml
- filename: fortitude21-com-categories-api-openapi.yml
  format: yaml
  label: Fortitude21 Categories API
  slug: fortitude21-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-categories-api-openapi.yml
- filename: fortitude21-com-ibc-dates-api-openapi.yml
  format: yaml
  label: Fortitude21 Ibc Dates API
  slug: fortitude21-com-ibc-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-ibc-dates-api-openapi.yml
- filename: fortitude21-com-jerry-cans-api-openapi.yml
  format: yaml
  label: Fortitude21 Jerry Cans API
  slug: fortitude21-com-jerry-cans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-jerry-cans-api-openapi.yml
- filename: fortitude21-com-products-api-openapi.yml
  format: yaml
  label: Fortitude21 Products API
  slug: fortitude21-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-products-api-openapi.yml
- filename: fortitude21-com-rfq-api-openapi.yml
  format: yaml
  label: Fortitude21 Rfq API
  slug: fortitude21-com-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-rfq-api-openapi.yml
- filename: fortitude21-com-un-decode-api-openapi.yml
  format: yaml
  label: Fortitude21 Un Decode API
  slug: fortitude21-com-un-decode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-un-decode-api-openapi.yml
- filename: fortitude21-com-un-packaging-api-openapi.yml
  format: yaml
  label: Fortitude21 Un Packaging API
  slug: fortitude21-com-un-packaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortitude21-com/openapi/fortitude21-com-un-packaging-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fortitude21.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 17 22:11:08 2027 GMT
  host: fortitude21.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fortitude21 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fortitude21, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fortitude21
provider_slug: fortitude21-com
slug: fortitude21-com-domain-security
source_filename: fortitude21-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fortitude21.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:11:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fortitude21.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortitude21-com/security/fortitude21-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Manufacturing
- Wholesale
- Containers
- OEM
- Singapore
---
