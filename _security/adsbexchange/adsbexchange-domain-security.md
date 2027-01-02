---
api_specs:
- filename: adsbexchange-geopolitical-filtering-api-openapi.yml
  format: yaml
  label: ADS-B Exchange Geopolitical Filtering API
  slug: adsbexchange-geopolitical-filtering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsbexchange/openapi/adsbexchange-geopolitical-filtering-api-openapi.yml
- filename: adsbexchange-geospatial-filtering-api-openapi.yml
  format: yaml
  label: ADS-B Exchange Geospatial Filtering API
  slug: adsbexchange-geospatial-filtering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsbexchange/openapi/adsbexchange-geospatial-filtering-api-openapi.yml
- filename: adsbexchange-live-positional-data-api-openapi.yml
  format: yaml
  label: ADS-B Exchange Live Positional Data API
  slug: adsbexchange-live-positional-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsbexchange/openapi/adsbexchange-live-positional-data-api-openapi.yml
- filename: adsbexchange-operations-api-openapi.yml
  format: yaml
  label: ADS-B Exchange Operations API
  slug: adsbexchange-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsbexchange/openapi/adsbexchange-operations-api-openapi.yml
- filename: adsbexchange-traces-api-openapi.yml
  format: yaml
  label: ADS-B Exchange Traces API
  slug: adsbexchange-traces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsbexchange/openapi/adsbexchange-traces-api-openapi.yml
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
  domain: adsbexchange.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 00:53:40 2027 GMT
  host: www.adsbexchange.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: gateway.adsbexchange.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ADS-B Exchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ADS-B Exchange, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ADS-B Exchange
provider_slug: adsbexchange
slug: adsbexchange-domain-security
source_filename: adsbexchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adsbexchange.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:53:40 2027 GMT\n  hsts: false\n- host: gateway.adsbexchange.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: adsbexchange.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adsbexchange/security/adsbexchange-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Aviation
- Flight Tracking
- ADS-B
- Aircraft
- Real-Time
- Military
- MLAT
---
