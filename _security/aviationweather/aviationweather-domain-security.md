---
api_specs:
- filename: aviationweather-navigational-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Navigational Data API
  slug: aviationweather-navigational-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-navigational-data-api-openapi.yml
- filename: aviationweather-weather-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Weather Data API
  slug: aviationweather-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-weather-data-api-openapi.yml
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
  domain: aviationweather.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: aviationweather.gov
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aviation Weather Center Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aviation Weather Center, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Aviation Weather Center
provider_slug: aviationweather
slug: aviationweather-domain-security
source_filename: aviationweather-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aviationweather.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: aviationweather.gov\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aviationweather/security/aviationweather-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aviation
- Weather
- Government
- NOAA
- NWS
- METAR
- TAF
- PIREP
- SIGMET
- AIRMET
- Open Data
- Public APIs
---
