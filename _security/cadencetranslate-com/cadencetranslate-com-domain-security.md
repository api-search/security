---
api_specs:
- filename: cadencetranslate-com-cadence-info-api-openapi.yml
  format: yaml
  label: Cadence Cadence Info API
  slug: cadencetranslate-com-cadence-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cadencetranslate-com/openapi/cadencetranslate-com-cadence-info-api-openapi.yml
- filename: cadencetranslate-com-orders-api-openapi.yml
  format: yaml
  label: Cadence Orders API
  slug: cadencetranslate-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cadencetranslate-com/openapi/cadencetranslate-com-orders-api-openapi.yml
- filename: cadencetranslate-com-public-api-openapi.yml
  format: yaml
  label: Cadence Public API
  slug: cadencetranslate-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cadencetranslate-com/openapi/cadencetranslate-com-public-api-openapi.yml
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
  domain: cadencetranslate.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - postman
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: www.cadencetranslate.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 02:10:28 2027 GMT
  host: api.cadencetranslate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cadence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cadence, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cadence
provider_slug: cadencetranslate-com
slug: cadencetranslate-com-domain-security
source_filename: cadencetranslate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cadencetranslate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.cadencetranslate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 02:10:28 2027 GMT\n  hsts: null\ndomains:\n- domain: cadencetranslate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cadencetranslate-com/security/cadencetranslate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Language Services
- Financial Technology
- Translation
- Global Markets
---
