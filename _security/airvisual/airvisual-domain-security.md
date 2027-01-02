---
api_specs:
- filename: airvisual-cities-api-openapi.yml
  format: yaml
  label: IQAir AirVisual Cities API
  slug: airvisual-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airvisual/openapi/airvisual-cities-api-openapi.yml
- filename: airvisual-countries-api-openapi.yml
  format: yaml
  label: IQAir AirVisual Countries API
  slug: airvisual-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airvisual/openapi/airvisual-countries-api-openapi.yml
- filename: airvisual-rankings-api-openapi.yml
  format: yaml
  label: IQAir AirVisual Rankings API
  slug: airvisual-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airvisual/openapi/airvisual-rankings-api-openapi.yml
- filename: airvisual-states-api-openapi.yml
  format: yaml
  label: IQAir AirVisual States API
  slug: airvisual-states-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airvisual/openapi/airvisual-states-api-openapi.yml
- filename: airvisual-stations-api-openapi.yml
  format: yaml
  label: IQAir AirVisual Stations API
  slug: airvisual-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airvisual/openapi/airvisual-stations-api-openapi.yml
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
  domain: iqair.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: airvisual.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
  - postman
hosts:
- cert_expires: Jan 28 19:31:54 2027 GMT
  host: www.iqair.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 00:35:12 2027 GMT
  host: api.airvisual.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: IQAir AirVisual Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IQAir AirVisual, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IQAir AirVisual
provider_slug: airvisual
slug: airvisual-domain-security
source_filename: airvisual-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.iqair.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:31:54 2027 GMT\n  hsts: null\n- host: api.airvisual.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 21 00:35:12 2027 GMT\n  hsts: false\ndomains:\n- domain: iqair.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: airvisual.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airvisual/security/airvisual-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Air Quality
- AQI
- PM2.5
- Weather
- Pollution
- Environmental Data
- Real-Time Data
---
