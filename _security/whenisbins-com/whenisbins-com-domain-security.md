---
api_specs:
- filename: whenisbins-com-addresses-api-openapi.yml
  format: yaml
  label: WhenIsBins Addresses API
  slug: whenisbins-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-addresses-api-openapi.yml
- filename: whenisbins-com-calendar-url-api-openapi.yml
  format: yaml
  label: WhenIsBins Calendar Url API
  slug: whenisbins-com-calendar-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-calendar-url-api-openapi.yml
- filename: whenisbins-com-councils-api-openapi.yml
  format: yaml
  label: WhenIsBins Councils API
  slug: whenisbins-com-councils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-councils-api-openapi.yml
- filename: whenisbins-com-lookups-api-openapi.yml
  format: yaml
  label: WhenIsBins Lookups API
  slug: whenisbins-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-lookups-api-openapi.yml
- filename: whenisbins-com-schedules-api-openapi.yml
  format: yaml
  label: WhenIsBins Schedules API
  slug: whenisbins-com-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-schedules-api-openapi.yml
- filename: whenisbins-com-waste-types-api-openapi.yml
  format: yaml
  label: WhenIsBins Waste Types API
  slug: whenisbins-com-waste-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whenisbins-com/openapi/whenisbins-com-waste-types-api-openapi.yml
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
  domain: whenisbins.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 10:21:51 2027 GMT
  host: whenisbins.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WhenIsBins Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhenIsBins, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: WhenIsBins
provider_slug: whenisbins-com
slug: whenisbins-com-domain-security
source_filename: whenisbins-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whenisbins.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:21:51 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: whenisbins.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whenisbins-com/security/whenisbins-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Bin Collection
- United Kingdom
- Waste
---
