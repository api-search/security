---
api_specs:
- filename: noaa-co-ops-benchmarks-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Benchmarks API
  slug: noaa-co-ops-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-benchmarks-api-openapi.yml
- filename: noaa-co-ops-datagetter-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Datagetter API
  slug: noaa-co-ops-datagetter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-datagetter-api-openapi.yml
- filename: noaa-co-ops-extremewaterlevels-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Extremewaterlevels API
  slug: noaa-co-ops-extremewaterlevels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-extremewaterlevels-api-openapi.yml
- filename: noaa-co-ops-htf-annual-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Htf Annual API
  slug: noaa-co-ops-htf-annual-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-htf-annual-api-openapi.yml
- filename: noaa-co-ops-htf-monthly-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Htf Monthly API
  slug: noaa-co-ops-htf-monthly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-htf-monthly-api-openapi.yml
- filename: noaa-co-ops-htf-projection-decadal-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Htf Projection Decadal API
  slug: noaa-co-ops-htf-projection-decadal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-htf-projection-decadal-api-openapi.yml
- filename: noaa-co-ops-peakwaterlevels-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Peakwaterlevels API
  slug: noaa-co-ops-peakwaterlevels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-peakwaterlevels-api-openapi.yml
- filename: noaa-co-ops-ports-json-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Ports.json API
  slug: noaa-co-ops-ports-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-ports-json-api-openapi.yml
- filename: noaa-co-ops-sealvltrends-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Sealvltrends API
  slug: noaa-co-ops-sealvltrends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-sealvltrends-api-openapi.yml
- filename: noaa-co-ops-slr-projections-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Slr Projections API
  slug: noaa-co-ops-slr-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-slr-projections-api-openapi.yml
- filename: noaa-co-ops-stations-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Stations API
  slug: noaa-co-ops-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-stations-api-openapi.yml
- filename: noaa-co-ops-stations-json-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Stations.json API
  slug: noaa-co-ops-stations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-stations-json-api-openapi.yml
- filename: noaa-co-ops-toptenwaterlevels-api-openapi.yml
  format: yaml
  label: NOAA CO-OPS Toptenwaterlevels API
  slug: noaa-co-ops-toptenwaterlevels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noaa-co-ops/openapi/noaa-co-ops-toptenwaterlevels-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "amazon.com"
  - 0 issue "ssl.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: noaa.gov
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: www.noaa.gov
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: tidesandcurrents.noaa.gov
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 13 23:59:59 2027 GMT
  host: api.tidesandcurrents.noaa.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NOAA CO-OPS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NOAA CO-OPS, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NOAA CO-OPS
provider_slug: noaa-co-ops
slug: noaa-co-ops-domain-security
source_filename: noaa-co-ops-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.noaa.gov\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\n- host: tidesandcurrents.noaa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tidesandcurrents.noaa.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: noaa.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/noaa-co-ops/security/noaa-co-ops-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- NOAA
- Tides
- Currents
- Oceanographic
- Water Level
- Weather
- Predictions
- Government
---
