---
api_specs:
- filename: spacex-capsules-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Capsules API
  slug: spacex-capsules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-capsules-api-openapi.yml
- filename: spacex-company-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Company API
  slug: spacex-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-company-api-openapi.yml
- filename: spacex-cores-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Cores API
  slug: spacex-cores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-cores-api-openapi.yml
- filename: spacex-crew-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Crew API
  slug: spacex-crew-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-crew-api-openapi.yml
- filename: spacex-dragons-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Dragons API
  slug: spacex-dragons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-dragons-api-openapi.yml
- filename: spacex-history-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) History API
  slug: spacex-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-history-api-openapi.yml
- filename: spacex-landpads-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Landpads API
  slug: spacex-landpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-landpads-api-openapi.yml
- filename: spacex-launches-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Launches API
  slug: spacex-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-launches-api-openapi.yml
- filename: spacex-launchpads-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Launchpads API
  slug: spacex-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-launchpads-api-openapi.yml
- filename: spacex-payloads-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Payloads API
  slug: spacex-payloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-payloads-api-openapi.yml
- filename: spacex-roadster-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Roadster API
  slug: spacex-roadster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-roadster-api-openapi.yml
- filename: spacex-rockets-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Rockets API
  slug: spacex-rockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-rockets-api-openapi.yml
- filename: spacex-ships-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Ships API
  slug: spacex-ships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-ships-api-openapi.yml
- filename: spacex-starlink-api-openapi.yml
  format: yaml
  label: SpaceX (Community API) Starlink API
  slug: spacex-starlink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spacex/openapi/spacex-starlink-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: spacexdata.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Mar  1 06:50:14 2027 GMT
  host: api.spacexdata.com
  hsts: null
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
name: SpaceX (Community API) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SpaceX (Community API), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: SpaceX (Community API)
provider_slug: spacex
slug: spacex-domain-security
source_filename: spacex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.spacexdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:50:14 2027 GMT\n  hsts: null\ndomains:\n- domain: spacexdata.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spacex/security/spacex-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Space
- Launches
- Satellite
- Starlink
- Falcon 9
- Falcon Heavy
- Dragon
- Rockets
- Open Source
- Community
- REST
- GraphQL
- Open Data
---
