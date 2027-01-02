---
api_specs:
- filename: swathapi-com-billing-api-openapi.yml
  format: yaml
  label: swathapi-com Billing API
  slug: swathapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-billing-api-openapi.yml
- filename: swathapi-com-monitors-api-openapi.yml
  format: yaml
  label: swathapi-com Monitors API
  slug: swathapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-monitors-api-openapi.yml
- filename: swathapi-com-property-api-openapi.yml
  format: yaml
  label: swathapi-com Property API
  slug: swathapi-com-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-property-api-openapi.yml
- filename: swathapi-com-signup-api-openapi.yml
  format: yaml
  label: swathapi-com Signup API
  slug: swathapi-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-signup-api-openapi.yml
- filename: swathapi-com-storms-api-openapi.yml
  format: yaml
  label: swathapi-com Storms API
  slug: swathapi-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-storms-api-openapi.yml
- filename: swathapi-com-swaths-api-openapi.yml
  format: yaml
  label: swathapi-com Swaths API
  slug: swathapi-com-swaths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-swaths-api-openapi.yml
- filename: swathapi-com-usage-api-openapi.yml
  format: yaml
  label: swathapi-com Usage API
  slug: swathapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-usage-api-openapi.yml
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
  domain: swathapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 17 00:11:20 2027 GMT
  host: swathapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: swathapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for swathapi-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: swathapi-com
provider_slug: swathapi-com
slug: swathapi-com-domain-security
source_filename: swathapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swathapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 00:11:20 2027 GMT\n  hsts: false\ndomains:\n- domain: swathapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swathapi-com/security/swathapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Weather
- Storm
- Artificial Intelligence
- NOAA
---
