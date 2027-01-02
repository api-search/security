---
api_specs:
- filename: stormglass-astronomy-api-openapi.yml
  format: yaml
  label: Stormglass Astronomy API
  slug: stormglass-astronomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-astronomy-api-openapi.yml
- filename: stormglass-bio-api-openapi.yml
  format: yaml
  label: Stormglass Bio API
  slug: stormglass-bio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-bio-api-openapi.yml
- filename: stormglass-elevation-api-openapi.yml
  format: yaml
  label: Stormglass Elevation API
  slug: stormglass-elevation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-elevation-api-openapi.yml
- filename: stormglass-marine-api-openapi.yml
  format: yaml
  label: Stormglass Marine API
  slug: stormglass-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-marine-api-openapi.yml
- filename: stormglass-solar-api-openapi.yml
  format: yaml
  label: Stormglass Solar API
  slug: stormglass-solar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-solar-api-openapi.yml
- filename: stormglass-tides-api-openapi.yml
  format: yaml
  label: Stormglass Tides API
  slug: stormglass-tides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-tides-api-openapi.yml
- filename: stormglass-weather-api-openapi.yml
  format: yaml
  label: Stormglass Weather API
  slug: stormglass-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-weather-api-openapi.yml
- filename: stormglass-elevation-bathymetry-api-openapi.yml
  format: yaml
  label: Stormglass Elevation & Bathymetry API
  slug: stormglass-elevation-bathymetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-elevation-bathymetry-api-openapi.yml
- filename: stormglass-historical-weather-api-openapi.yml
  format: yaml
  label: Stormglass Historical Weather API
  slug: stormglass-historical-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-historical-weather-api-openapi.yml
- filename: stormglass-tide-api-openapi.yml
  format: yaml
  label: Stormglass Tide API
  slug: stormglass-tide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-tide-api-openapi.yml
- filename: stormglass-weather-forecast-api-openapi.yml
  format: yaml
  label: Stormglass Weather Forecast API
  slug: stormglass-weather-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stormglass/openapi/stormglass-weather-forecast-api-openapi.yml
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
  domain: stormglass.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 22 12:05:35 2027 GMT
  host: stormglass.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:06:14 2027 GMT
  host: api.stormglass.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Stormglass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stormglass, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stormglass
provider_slug: stormglass
slug: stormglass-domain-security
source_filename: stormglass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stormglass.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 12:05:35 2027 GMT\n  hsts: false\n- host: api.stormglass.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:06:14 2027 GMT\n  hsts: null\ndomains:\n- domain: stormglass.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stormglass/security/stormglass-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Astronomy
- Bio
- Climate
- Elevation
- Forecasting
- Marine
- Ocean
- Solar
- Tides
- Weather
- Wind
---
