---
api_specs:
- filename: monarcha-country-border-api-openapi.yml
  format: yaml
  label: Monarcha Country Border API
  slug: monarcha-country-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-country-border-api-openapi.yml
- filename: monarcha-geocode-api-openapi.yml
  format: yaml
  label: Monarcha Geocode API
  slug: monarcha-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-geocode-api-openapi.yml
- filename: monarcha-health-api-openapi.yml
  format: yaml
  label: Monarcha Health API
  slug: monarcha-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-health-api-openapi.yml
- filename: monarcha-monarcha-gis-api-api-openapi.yml
  format: yaml
  label: Monarcha Monarcha GIS API
  slug: monarcha-monarcha-gis-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-monarcha-gis-api-api-openapi.yml
- filename: monarcha-nl-geocode-advanced-api-openapi.yml
  format: yaml
  label: Monarcha Nl Geocode Advanced API
  slug: monarcha-nl-geocode-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-nl-geocode-advanced-api-openapi.yml
- filename: monarcha-ocean-border-api-openapi.yml
  format: yaml
  label: Monarcha Ocean Border API
  slug: monarcha-ocean-border-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-ocean-border-api-openapi.yml
- filename: monarcha-osm-api-openapi.yml
  format: yaml
  label: Monarcha Osm API
  slug: monarcha-osm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-osm-api-openapi.yml
- filename: monarcha-water-feature-api-openapi.yml
  format: yaml
  label: Monarcha Water Feature API
  slug: monarcha-water-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monarcha/openapi/monarcha-water-feature-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-22'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: monarcha.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 19:56:21 2027 GMT
  host: monarcha.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Monarcha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monarcha, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Monarcha
provider_slug: monarcha
slug: monarcha-domain-security
source_filename: monarcha-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: monarcha.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:56:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: monarcha.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/monarcha/security/monarcha-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Predictive Analytics
- Enterprise Data
- Machine Learning
---
