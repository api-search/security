---
api_specs:
- filename: africacompliancedata-com-countries-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Countries API
  slug: africacompliancedata-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-countries-api-openapi.yml
- filename: africacompliancedata-com-holidays-and-business-days-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Holidays and business days API
  slug: africacompliancedata-com-holidays-and-business-days-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-holidays-and-business-days-api-openapi.yml
- filename: africacompliancedata-com-private-mode-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Private mode API
  slug: africacompliancedata-com-private-mode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-private-mode-api-openapi.yml
- filename: africacompliancedata-com-public-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Public API
  slug: africacompliancedata-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-public-api-openapi.yml
- filename: africacompliancedata-com-tax-data-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Tax data API
  slug: africacompliancedata-com-tax-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-tax-data-api-openapi.yml
- filename: africacompliancedata-com-webhooks-api-openapi.yml
  format: yaml
  label: africacompliancedata-com Webhooks API
  slug: africacompliancedata-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africacompliancedata-com/openapi/africacompliancedata-com-webhooks-api-openapi.yml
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
  domain: africacompliancedata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Mar  9 06:28:19 2027 GMT
  host: africacompliancedata.com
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
- cert_expires: Mar  9 06:23:02 2027 GMT
  host: api.africacompliancedata.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: africacompliancedata-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for africacompliancedata-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: africacompliancedata-com
provider_slug: africacompliancedata-com
slug: africacompliancedata-com-domain-security
source_filename: africacompliancedata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: africacompliancedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 06:28:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.africacompliancedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 06:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: africacompliancedata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/africacompliancedata-com/security/africacompliancedata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Africa
- Compliance
- Tax
- Holidays
- Data
---
