---
api_specs:
- filename: przypominamy-com-czarna-lista-api-openapi.yml
  format: yaml
  label: przypominamy-com Czarna lista API
  slug: przypominamy-com-czarna-lista-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-czarna-lista-api-openapi.yml
- filename: przypominamy-com-kontakty-i-grupy-api-openapi.yml
  format: yaml
  label: przypominamy-com Kontakty i grupy API
  slug: przypominamy-com-kontakty-i-grupy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-kontakty-i-grupy-api-openapi.yml
- filename: przypominamy-com-konto-api-openapi.yml
  format: yaml
  label: przypominamy-com Konto API
  slug: przypominamy-com-konto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-konto-api-openapi.yml
- filename: przypominamy-com-linki-api-openapi.yml
  format: yaml
  label: przypominamy-com Linki API
  slug: przypominamy-com-linki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-linki-api-openapi.yml
- filename: przypominamy-com-numery-api-openapi.yml
  format: yaml
  label: przypominamy-com Numery API
  slug: przypominamy-com-numery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-numery-api-openapi.yml
- filename: przypominamy-com-odpowiedzi-2-way-api-openapi.yml
  format: yaml
  label: przypominamy-com Odpowiedzi (2-way) API
  slug: przypominamy-com-odpowiedzi-2-way-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-odpowiedzi-2-way-api-openapi.yml
- filename: przypominamy-com-status-api-openapi.yml
  format: yaml
  label: przypominamy-com Status API
  slug: przypominamy-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-status-api-openapi.yml
- filename: przypominamy-com-szablony-api-openapi.yml
  format: yaml
  label: przypominamy-com Szablony API
  slug: przypominamy-com-szablony-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-szablony-api-openapi.yml
- filename: przypominamy-com-wiadomo-ci-api-openapi.yml
  format: yaml
  label: przypominamy-com Wiadomości API
  slug: przypominamy-com-wiadomo-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/przypominamy-com/openapi/przypominamy-com-wiadomo-ci-api-openapi.yml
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
  domain: przypominamy.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 22:20:11 2027 GMT
  host: przypominamy.com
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
- cert_expires: Jan 31 10:28:46 2027 GMT
  host: api.przypominamy.com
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
name: przypominamy-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for przypominamy-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: przypominamy-com
provider_slug: przypominamy-com
slug: przypominamy-com-domain-security
source_filename: przypominamy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: przypominamy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:20:11 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.przypominamy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:28:46 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: przypominamy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/przypominamy-com/security/przypominamy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SMS
- Communications
- Poland
- Messaging
---
