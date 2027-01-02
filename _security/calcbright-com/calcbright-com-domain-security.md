---
api_specs:
- filename: calcbright-com-conversion-api-openapi.yml
  format: yaml
  label: CalcBright Conversion API
  slug: calcbright-com-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-conversion-api-openapi.yml
- filename: calcbright-com-datetime-api-openapi.yml
  format: yaml
  label: CalcBright Date Time API
  slug: calcbright-com-datetime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-datetime-api-openapi.yml
- filename: calcbright-com-everyday-api-openapi.yml
  format: yaml
  label: CalcBright Everyday API
  slug: calcbright-com-everyday-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-everyday-api-openapi.yml
- filename: calcbright-com-finance-api-openapi.yml
  format: yaml
  label: CalcBright Finance API
  slug: calcbright-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-finance-api-openapi.yml
- filename: calcbright-com-health-api-openapi.yml
  format: yaml
  label: CalcBright Health API
  slug: calcbright-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-health-api-openapi.yml
- filename: calcbright-com-math-api-openapi.yml
  format: yaml
  label: CalcBright Math API
  slug: calcbright-com-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calcbright-com/openapi/calcbright-com-math-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: calcbright.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 23:45:21 2027 GMT
  host: calcbright.com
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
name: CalcBright Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CalcBright, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CalcBright
provider_slug: calcbright-com
slug: calcbright-com-domain-security
source_filename: calcbright-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: calcbright.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:45:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: calcbright.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/calcbright-com/security/calcbright-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Calculator
- Middle East
- Tax
- Salary
---
