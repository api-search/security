---
api_specs:
- filename: weenat-authentication-api-openapi.yml
  format: yaml
  label: Weenat Authentication API
  slug: weenat-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-authentication-api-openapi.yml
- filename: weenat-data-api-openapi.yml
  format: yaml
  label: Weenat Data API
  slug: weenat-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-data-api-openapi.yml
- filename: weenat-device-api-openapi.yml
  format: yaml
  label: Weenat Device API
  slug: weenat-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-device-api-openapi.yml
- filename: weenat-farm-api-openapi.yml
  format: yaml
  label: Weenat Farm API
  slug: weenat-farm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-farm-api-openapi.yml
- filename: weenat-metadata-api-openapi.yml
  format: yaml
  label: Weenat Metadata API
  slug: weenat-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-metadata-api-openapi.yml
- filename: weenat-network-api-openapi.yml
  format: yaml
  label: Weenat Network API
  slug: weenat-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-network-api-openapi.yml
- filename: weenat-plot-api-openapi.yml
  format: yaml
  label: Weenat Plot API
  slug: weenat-plot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-plot-api-openapi.yml
- filename: weenat-weather-data-api-openapi.yml
  format: yaml
  label: Weenat Weather Data API
  slug: weenat-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weenat/openapi/weenat-weather-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: weenat.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - postman
hosts:
- cert_expires: Feb 11 05:06:31 2027 GMT
  host: weenat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Weenat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weenat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Weenat
provider_slug: weenat
slug: weenat-domain-security
source_filename: weenat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weenat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:06:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weenat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weenat/security/weenat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agriculture
- AgTech
- Weather
- Irrigation
- IoT
- Sensors
- Soil Moisture
---
