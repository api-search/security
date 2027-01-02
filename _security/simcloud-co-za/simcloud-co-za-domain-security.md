---
api_specs:
- filename: simcloud-co-za-airtime-api-openapi.yml
  format: yaml
  label: SIMcloud Airtime API
  slug: simcloud-co-za-airtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-airtime-api-openapi.yml
- filename: simcloud-co-za-balance-api-openapi.yml
  format: yaml
  label: SIMcloud Balance API
  slug: simcloud-co-za-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-balance-api-openapi.yml
- filename: simcloud-co-za-data-api-openapi.yml
  format: yaml
  label: SIMcloud Data API
  slug: simcloud-co-za-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-data-api-openapi.yml
- filename: simcloud-co-za-electricity-api-openapi.yml
  format: yaml
  label: SIMcloud Electricity API
  slug: simcloud-co-za-electricity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-electricity-api-openapi.yml
- filename: simcloud-co-za-network-lookup-api-openapi.yml
  format: yaml
  label: SIMcloud Network Lookup API
  slug: simcloud-co-za-network-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-network-lookup-api-openapi.yml
- filename: simcloud-co-za-registration-api-openapi.yml
  format: yaml
  label: SIMcloud Registration API
  slug: simcloud-co-za-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-registration-api-openapi.yml
- filename: simcloud-co-za-sms-api-openapi.yml
  format: yaml
  label: SIMcloud SMS API
  slug: simcloud-co-za-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-sms-api-openapi.yml
- filename: simcloud-co-za-transaction-history-api-openapi.yml
  format: yaml
  label: SIMcloud Transaction History API
  slug: simcloud-co-za-transaction-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-transaction-history-api-openapi.yml
- filename: simcloud-co-za-vas-api-openapi.yml
  format: yaml
  label: SIMcloud VAS API
  slug: simcloud-co-za-vas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simcloud-co-za/openapi/simcloud-co-za-vas-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simcloud.co.za
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 16:03:33 2027 GMT
  host: simcloud.co.za
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SIMcloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SIMcloud, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SIMcloud
provider_slug: simcloud-co-za
slug: simcloud-co-za-domain-security
source_filename: simcloud-co-za-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simcloud.co.za\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:03:33 2027 GMT\n  hsts: false\ndomains:\n- domain: simcloud.co.za\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simcloud-co-za/security/simcloud-co-za-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Telecommunications
- South Africa
- Bulk Recharge
- Payments
---
