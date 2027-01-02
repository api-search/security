---
api_specs:
- filename: us-abilityone-commission-agencies-api-openapi.yml
  format: yaml
  label: US AbilityOne Commission Agencies API
  slug: us-abilityone-commission-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-abilityone-commission/openapi/us-abilityone-commission-agencies-api-openapi.yml
- filename: us-abilityone-commission-products-api-openapi.yml
  format: yaml
  label: US AbilityOne Commission Products API
  slug: us-abilityone-commission-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-abilityone-commission/openapi/us-abilityone-commission-products-api-openapi.yml
- filename: us-abilityone-commission-reports-api-openapi.yml
  format: yaml
  label: US AbilityOne Commission Reports API
  slug: us-abilityone-commission-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-abilityone-commission/openapi/us-abilityone-commission-reports-api-openapi.yml
- filename: us-abilityone-commission-services-api-openapi.yml
  format: yaml
  label: US AbilityOne Commission Services API
  slug: us-abilityone-commission-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/us-abilityone-commission/openapi/us-abilityone-commission-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: abilityone.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: www.abilityone.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: plims.abilityone.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: US AbilityOne Commission Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US AbilityOne Commission, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: US AbilityOne Commission
provider_slug: us-abilityone-commission
slug: us-abilityone-commission-domain-security
source_filename: us-abilityone-commission-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abilityone.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: false\n- host: plims.abilityone.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: abilityone.gov\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/us-abilityone-commission/security/us-abilityone-commission-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Federal Government
- Disability Employment
- Procurement
- Non-Profit
- Accessibility
---
