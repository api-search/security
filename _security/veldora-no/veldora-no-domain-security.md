---
api_specs:
- filename: veldora-no-addresses-api-openapi.yml
  format: yaml
  label: veldora-no Addresses API
  slug: veldora-no-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-addresses-api-openapi.yml
- filename: veldora-no-alerts-api-openapi.yml
  format: yaml
  label: veldora-no Alerts API
  slug: veldora-no-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-alerts-api-openapi.yml
- filename: veldora-no-companies-api-openapi.yml
  format: yaml
  label: veldora-no Companies API
  slug: veldora-no-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-companies-api-openapi.yml
- filename: veldora-no-exchange-rates-api-openapi.yml
  format: yaml
  label: veldora-no Exchange Rates API
  slug: veldora-no-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-exchange-rates-api-openapi.yml
- filename: veldora-no-fi-api-openapi.yml
  format: yaml
  label: veldora-no Fi API
  slug: veldora-no-fi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-fi-api-openapi.yml
- filename: veldora-no-health-api-openapi.yml
  format: yaml
  label: veldora-no Health API
  slug: veldora-no-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-health-api-openapi.yml
- filename: veldora-no-laws-api-openapi.yml
  format: yaml
  label: veldora-no Laws API
  slug: veldora-no-laws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-laws-api-openapi.yml
- filename: veldora-no-statistics-api-openapi.yml
  format: yaml
  label: veldora-no Statistics API
  slug: veldora-no-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-statistics-api-openapi.yml
- filename: veldora-no-tenders-api-openapi.yml
  format: yaml
  label: veldora-no Tenders API
  slug: veldora-no-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veldora-no/openapi/veldora-no-tenders-api-openapi.yml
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
  domain: veldora.no
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 08:37:34 2027 GMT
  host: veldora.no
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: veldora-no Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for veldora-no, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: veldora-no
provider_slug: veldora-no
slug: veldora-no-domain-security
source_filename: veldora-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veldora.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:37:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: veldora.no\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veldora-no/security/veldora-no-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data
- Norway
- Artificial Intelligence
- Public Data
---
