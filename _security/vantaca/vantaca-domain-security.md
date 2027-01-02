---
api_specs:
- filename: vantaca-ap-api-openapi.yml
  format: yaml
  label: Vantaca /AP/ API
  slug: vantaca-ap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantaca/openapi/vantaca-ap-api-openapi.yml
- filename: vantaca-read-api-openapi.yml
  format: yaml
  label: Vantaca /read/ API
  slug: vantaca-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantaca/openapi/vantaca-read-api-openapi.yml
- filename: vantaca-write-api-openapi.yml
  format: yaml
  label: Vantaca /write/ API
  slug: vantaca-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vantaca/openapi/vantaca-write-api-openapi.yml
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
  domain: vantaca.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - notion
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swaggerhub.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 11:38:34 2027 GMT
  host: www.vantaca.com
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
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: app.swaggerhub.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 19:01:47 2027 GMT
  host: api.vantaca.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vantaca Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vantaca, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Vantaca
provider_slug: vantaca
slug: vantaca-domain-security
source_filename: vantaca-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vantaca.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:38:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.swaggerhub.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: null\n- host: api.vantaca.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 19:01:47 2027 GMT\n  hsts: null\ndomains:\n- domain: vantaca.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - notion\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: swaggerhub.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vantaca/security/vantaca-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HOA
- Community Association Management
- CAM
- Property Management
- Real Estate
- Accounting
- Workflow Automation
- Vendor Management
---
