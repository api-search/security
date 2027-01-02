---
api_specs:
- filename: spp-forecasting-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Forecasting API
  slug: spp-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-forecasting-api-openapi.yml
- filename: spp-monitoring-sets-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Monitoring Sets API
  slug: spp-monitoring-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-monitoring-sets-api-openapi.yml
- filename: spp-seasonal-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Seasonal API
  slug: spp-seasonal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-seasonal-api-openapi.yml
- filename: spp-seasonal-overrides-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Seasonal Overrides API
  slug: spp-seasonal-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-seasonal-overrides-api-openapi.yml
- filename: spp-temporary-aar-exceptions-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Temporary AAR Exceptions API
  slug: spp-temporary-aar-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-temporary-aar-exceptions-api-openapi.yml
- filename: spp-realtime-api-openapi.yml
  format: yaml
  label: Southwest Power Pool Realtime API
  slug: spp-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spp/openapi/spp-realtime-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spp.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 18:24:24 2027 GMT
  host: www.spp.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 13:43:12 2027 GMT
  host: portal.spp.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 29 18:24:24 2027 GMT
  host: spp.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Southwest Power Pool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Southwest Power Pool, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Southwest Power Pool
provider_slug: spp
slug: spp-domain-security
source_filename: spp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spp.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:24:24 2027 GMT\n  hsts: false\n- host: portal.spp.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  9 13:43:12 2027 GMT\n  hsts: false\n- host: spp.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:24:24 2027 GMT\n  hsts: false\ndomains:\n- domain: spp.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - cisco\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spp/security/spp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- United States
- Energy Markets
- Electricity
- Grid
- Utilities
- Renewables
- Market Data
- Transmission
- System Operator
---
