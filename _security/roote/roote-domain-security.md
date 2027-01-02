---
api_specs:
- filename: roote-capabilities-api-openapi.yml
  format: yaml
  label: ROOTE Capabilities API
  slug: roote-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-capabilities-api-openapi.yml
- filename: roote-changelog-json-api-openapi.yml
  format: yaml
  label: ROOTE Changelog.json API
  slug: roote-changelog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-changelog-json-api-openapi.yml
- filename: roote-charging-api-openapi.yml
  format: yaml
  label: ROOTE Charging API
  slug: roote-charging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-charging-api-openapi.yml
- filename: roote-geocode-api-openapi.yml
  format: yaml
  label: ROOTE Geocode API
  slug: roote-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-geocode-api-openapi.yml
- filename: roote-health-api-openapi.yml
  format: yaml
  label: ROOTE Health API
  slug: roote-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-health-api-openapi.yml
- filename: roote-mobility-api-openapi.yml
  format: yaml
  label: ROOTE Mobility API
  slug: roote-mobility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-mobility-api-openapi.yml
- filename: roote-nearby-api-openapi.yml
  format: yaml
  label: ROOTE Nearby API
  slug: roote-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-nearby-api-openapi.yml
- filename: roote-openapi-json-api-openapi.yml
  format: yaml
  label: ROOTE Openapi.json API
  slug: roote-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-openapi-json-api-openapi.yml
- filename: roote-parking-api-openapi.yml
  format: yaml
  label: ROOTE Parking API
  slug: roote-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-parking-api-openapi.yml
- filename: roote-place-search-api-openapi.yml
  format: yaml
  label: ROOTE Place Search API
  slug: roote-place-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-place-search-api-openapi.yml
- filename: roote-reverse-geocode-api-openapi.yml
  format: yaml
  label: ROOTE Reverse Geocode API
  slug: roote-reverse-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-reverse-geocode-api-openapi.yml
- filename: roote-ride-hailing-api-openapi.yml
  format: yaml
  label: ROOTE Ride Hailing API
  slug: roote-ride-hailing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-ride-hailing-api-openapi.yml
- filename: roote-services-api-openapi.yml
  format: yaml
  label: ROOTE Services API
  slug: roote-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-services-api-openapi.yml
- filename: roote-transit-api-openapi.yml
  format: yaml
  label: ROOTE Transit API
  slug: roote-transit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-transit-api-openapi.yml
- filename: roote-usage-api-openapi.yml
  format: yaml
  label: ROOTE Usage API
  slug: roote-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roote/openapi/roote-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: roote.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 10 01:52:00 2027 GMT
  host: roote.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 26 17:21:02 2026 GMT
  host: doc.roote.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 02:49:27 2027 GMT
  host: api.roote.ai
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
name: ROOTE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ROOTE, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ROOTE
provider_slug: roote
slug: roote-domain-security
source_filename: roote-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roote.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:52:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.roote.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 17:21:02 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.roote.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:49:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roote.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/roote/security/roote-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Mobility
- French
- Artificial Intelligence
- Transportation
---
