---
api_specs:
- filename: foursquare-ask-api-openapi.yml
  format: yaml
  label: Foursquare Ask API
  slug: foursquare-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-ask-api-openapi.yml
- filename: foursquare-autocomplete-api-openapi.yml
  format: yaml
  label: Foursquare Autocomplete API
  slug: foursquare-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-autocomplete-api-openapi.yml
- filename: foursquare-details-api-openapi.yml
  format: yaml
  label: Foursquare Details API
  slug: foursquare-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-details-api-openapi.yml
- filename: foursquare-geotagging-api-openapi.yml
  format: yaml
  label: Foursquare Geotagging API
  slug: foursquare-geotagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-geotagging-api-openapi.yml
- filename: foursquare-match-api-openapi.yml
  format: yaml
  label: Foursquare Match API
  slug: foursquare-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-match-api-openapi.yml
- filename: foursquare-photos-api-openapi.yml
  format: yaml
  label: Foursquare Photos API
  slug: foursquare-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-photos-api-openapi.yml
- filename: foursquare-search-api-openapi.yml
  format: yaml
  label: Foursquare Search API
  slug: foursquare-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-search-api-openapi.yml
- filename: foursquare-tips-api-openapi.yml
  format: yaml
  label: Foursquare Tips API
  slug: foursquare-tips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foursquare/openapi/foursquare-tips-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: foursquare.com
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
  - docusign
  - facebook
  - google
  - openai
hosts:
- cert_expires: Mar 15 19:48:05 2027 GMT
  host: foursquare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 19:24:00 2027 GMT
  host: docs.foursquare.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 15 19:48:17 2027 GMT
  host: places-api.foursquare.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Foursquare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Foursquare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Foursquare
provider_slug: foursquare
slug: foursquare-domain-security
source_filename: foursquare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: foursquare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:48:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.foursquare.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:24:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: places-api.foursquare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 19:48:17 2027 GMT\n  hsts: null\ndomains:\n- domain: foursquare.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/foursquare/security/foursquare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Location
- Places
- Geocoding
- Recommendations
- Reviews
- Movement
- Geospatial
---
