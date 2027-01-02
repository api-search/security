---
api_specs:
- filename: planet-labs-data-item-types-api-openapi.yml
  format: yaml
  label: Planet Labs Data - Item Types API
  slug: planet-labs-data-item-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-data-item-types-api-openapi.yml
- filename: planet-labs-data-items-api-openapi.yml
  format: yaml
  label: Planet Labs Data - Items API
  slug: planet-labs-data-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-data-items-api-openapi.yml
- filename: planet-labs-data-search-api-openapi.yml
  format: yaml
  label: Planet Labs Data - Search API
  slug: planet-labs-data-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-data-search-api-openapi.yml
- filename: planet-labs-data-stats-api-openapi.yml
  format: yaml
  label: Planet Labs Data - Stats API
  slug: planet-labs-data-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-data-stats-api-openapi.yml
- filename: planet-labs-orders-api-openapi.yml
  format: yaml
  label: Planet Labs Orders API
  slug: planet-labs-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-orders-api-openapi.yml
- filename: planet-labs-subscriptions-api-openapi.yml
  format: yaml
  label: Planet Labs Subscriptions API
  slug: planet-labs-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planet-labs/openapi/planet-labs-subscriptions-api-openapi.yml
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
  domain: planet.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - dropbox
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: www.planet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 01:11:40 2027 GMT
  host: docs.planet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 16:40:23 2027 GMT
  host: api.planet.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Planet Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Planet Labs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Planet Labs
provider_slug: planet-labs
slug: planet-labs-domain-security
source_filename: planet-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.planet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.planet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:11:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.planet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 16:40:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: planet.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planet-labs/security/planet-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Earth Observation
- Satellite Imagery
- Geospatial
- Planet Scope
- Sky Sat
- Pelican
- Tasking
- Basemaps
- Analytics
- Subscription
- STAC
- GIS
- Satellite
- Remote Sensing
---
