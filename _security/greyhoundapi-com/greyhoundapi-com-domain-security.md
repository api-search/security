---
api_specs:
- filename: greyhoundapi-com-breeding-api-openapi.yml
  format: yaml
  label: Greyhound API Breeding API
  slug: greyhoundapi-com-breeding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-breeding-api-openapi.yml
- filename: greyhoundapi-com-dogs-api-openapi.yml
  format: yaml
  label: Greyhound API Dogs API
  slug: greyhoundapi-com-dogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-dogs-api-openapi.yml
- filename: greyhoundapi-com-meetings-api-openapi.yml
  format: yaml
  label: Greyhound API Meetings API
  slug: greyhoundapi-com-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-meetings-api-openapi.yml
- filename: greyhoundapi-com-owners-api-openapi.yml
  format: yaml
  label: Greyhound API Owners API
  slug: greyhoundapi-com-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-owners-api-openapi.yml
- filename: greyhoundapi-com-platform-reference-api-openapi.yml
  format: yaml
  label: Greyhound API Platform & reference API
  slug: greyhoundapi-com-platform-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-platform-reference-api-openapi.yml
- filename: greyhoundapi-com-race-commentary-api-openapi.yml
  format: yaml
  label: Greyhound API Race commentary API
  slug: greyhoundapi-com-race-commentary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-race-commentary-api-openapi.yml
- filename: greyhoundapi-com-racecards-api-openapi.yml
  format: yaml
  label: Greyhound API Racecards API
  slug: greyhoundapi-com-racecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-racecards-api-openapi.yml
- filename: greyhoundapi-com-races-api-openapi.yml
  format: yaml
  label: Greyhound API Races API
  slug: greyhoundapi-com-races-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-races-api-openapi.yml
- filename: greyhoundapi-com-results-api-openapi.yml
  format: yaml
  label: Greyhound API Results API
  slug: greyhoundapi-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-results-api-openapi.yml
- filename: greyhoundapi-com-tracks-api-openapi.yml
  format: yaml
  label: Greyhound API Tracks API
  slug: greyhoundapi-com-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-tracks-api-openapi.yml
- filename: greyhoundapi-com-trainers-api-openapi.yml
  format: yaml
  label: Greyhound API Trainers API
  slug: greyhoundapi-com-trainers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-trainers-api-openapi.yml
- filename: greyhoundapi-com-weather-api-openapi.yml
  format: yaml
  label: Greyhound API Weather API
  slug: greyhoundapi-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/greyhoundapi-com/openapi/greyhoundapi-com-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-27'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: greyhoundapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 13:43:50 2027 GMT
  host: greyhoundapi.com
  hsts: false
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
name: Greyhound API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Greyhound API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Greyhound API
provider_slug: greyhoundapi-com
slug: greyhoundapi-com-domain-security
source_filename: greyhoundapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: greyhoundapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:43:50 2027 GMT\n  hsts: false\ndomains:\n- domain: greyhoundapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/greyhoundapi-com/security/greyhoundapi-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Racing
- SportsData
- API
- Greyhound
---
