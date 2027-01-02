---
api_specs:
- filename: temsor-com-account-api-openapi.yml
  format: yaml
  label: Temsor Account API
  slug: temsor-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-account-api-openapi.yml
- filename: temsor-com-address-api-openapi.yml
  format: yaml
  label: Temsor Address API
  slug: temsor-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-address-api-openapi.yml
- filename: temsor-com-calendar-api-openapi.yml
  format: yaml
  label: Temsor Calendar API
  slug: temsor-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-calendar-api-openapi.yml
- filename: temsor-com-finance-api-openapi.yml
  format: yaml
  label: Temsor Finance API
  slug: temsor-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-finance-api-openapi.yml
- filename: temsor-com-pbx-search-api-openapi.yml
  format: yaml
  label: Temsor PBX Search API
  slug: temsor-com-pbx-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-pbx-search-api-openapi.yml
- filename: temsor-com-turkey-api-openapi.yml
  format: yaml
  label: Temsor Turkey API
  slug: temsor-com-turkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-turkey-api-openapi.yml
- filename: temsor-com-validation-api-openapi.yml
  format: yaml
  label: Temsor Validation API
  slug: temsor-com-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temsor-com/openapi/temsor-com-validation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: temsor.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 03:33:51 2027 GMT
  host: temsor.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 31 03:33:51 2027 GMT
  host: api.temsor.com
  hsts: true
  hsts_max_age: 15552000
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
name: Temsor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Temsor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Temsor
provider_slug: temsor-com
slug: temsor-com-domain-security
source_filename: temsor-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: temsor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.temsor.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 03:33:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: temsor.com\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/temsor-com/security/temsor-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Voice
- Communications
- Software-as-a-Service
- Telephony
---
