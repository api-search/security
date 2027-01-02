---
api_specs:
- filename: maxmind-geoip-city-api-openapi.yml
  format: yaml
  label: MaxMind GeoIP City API
  slug: maxmind-geoip-city-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-geoip-city-api-openapi.yml
- filename: maxmind-geoip-country-api-openapi.yml
  format: yaml
  label: MaxMind GeoIP Country API
  slug: maxmind-geoip-country-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-geoip-country-api-openapi.yml
- filename: maxmind-geoip-insights-api-openapi.yml
  format: yaml
  label: MaxMind GeoIP Insights API
  slug: maxmind-geoip-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-geoip-insights-api-openapi.yml
- filename: maxmind-minfraud-factors-api-openapi.yml
  format: yaml
  label: MaxMind minFraud Factors API
  slug: maxmind-minfraud-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-minfraud-factors-api-openapi.yml
- filename: maxmind-minfraud-insights-api-openapi.yml
  format: yaml
  label: MaxMind minFraud Insights API
  slug: maxmind-minfraud-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-minfraud-insights-api-openapi.yml
- filename: maxmind-minfraud-score-api-openapi.yml
  format: yaml
  label: MaxMind minFraud Score API
  slug: maxmind-minfraud-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxmind/openapi/maxmind-minfraud-score-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: maxmind.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - docusign
  - google
  - openai
  - stripe
hosts:
- cert_expires: Jan 27 18:05:33 2027 GMT
  host: www.maxmind.com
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
- cert_expires: Feb 14 23:28:14 2027 GMT
  host: dev.maxmind.com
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
- cert_expires: Feb 13 06:12:15 2027 GMT
  host: geoip.maxmind.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MaxMind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MaxMind, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: MaxMind
provider_slug: maxmind
slug: maxmind-domain-security
source_filename: maxmind-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.maxmind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 18:05:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.maxmind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:28:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: geoip.maxmind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:12:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: maxmind.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue\
  \ \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - docusign\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maxmind/security/maxmind-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IP Intelligence
- Geolocation
- Fraud Prevention
- Risk Scoring
- VPN Detection
- Proxy Detection
- ISP Data
- GeoIP
---
