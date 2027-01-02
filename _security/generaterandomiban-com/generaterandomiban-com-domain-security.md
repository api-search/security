---
api_specs:
- filename: generaterandomiban-com-countries-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Countries API
  slug: generaterandomiban-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-countries-api-openapi.yml
- filename: generaterandomiban-com-generation-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Generation API
  slug: generaterandomiban-com-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-generation-api-openapi.yml
- filename: generaterandomiban-com-service-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Service API
  slug: generaterandomiban-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-service-api-openapi.yml
- filename: generaterandomiban-com-validation-api-openapi.yml
  format: yaml
  label: Random IBAN Generator Validation API
  slug: generaterandomiban-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/generaterandomiban-com/openapi/generaterandomiban-com-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: generaterandomiban.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: generaterandomiban.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 11:35:05 2027 GMT
  host: generaterandomiban.com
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
name: Random IBAN Generator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Random IBAN Generator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Random IBAN Generator
provider_slug: generaterandomiban-com
slug: generaterandomiban-com-domain-security
source_filename: generaterandomiban-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: generaterandomiban.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 11:35:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: generaterandomiban.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: generaterandomiban.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/generaterandomiban-com/security/generaterandomiban-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Testing
- Utilities
- Open Source
---
