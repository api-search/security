---
api_specs:
- filename: flightaware-airports-api-openapi.yml
  format: yaml
  label: FlightAware Airports API
  slug: flightaware-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-airports-api-openapi.yml
- filename: flightaware-alerts-api-openapi.yml
  format: yaml
  label: FlightAware Alerts API
  slug: flightaware-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-alerts-api-openapi.yml
- filename: flightaware-flights-api-openapi.yml
  format: yaml
  label: FlightAware Flights API
  slug: flightaware-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-flights-api-openapi.yml
- filename: flightaware-foresight-api-openapi.yml
  format: yaml
  label: FlightAware Foresight API
  slug: flightaware-foresight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-foresight-api-openapi.yml
- filename: flightaware-history-api-openapi.yml
  format: yaml
  label: FlightAware History API
  slug: flightaware-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-history-api-openapi.yml
- filename: flightaware-miscellaneous-api-openapi.yml
  format: yaml
  label: FlightAware Miscellaneous API
  slug: flightaware-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-miscellaneous-api-openapi.yml
- filename: flightaware-operators-api-openapi.yml
  format: yaml
  label: FlightAware Operators API
  slug: flightaware-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-operators-api-openapi.yml
- filename: flightaware-account-api-openapi.yml
  format: yaml
  label: FlightAware Account API
  slug: flightaware-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: flightaware.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb  7 20:17:41 2027 GMT
  host: www.flightaware.com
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
- cert_expires: Feb 16 15:23:27 2027 GMT
  host: aeroapi.flightaware.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FlightAware Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FlightAware, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FlightAware
provider_slug: flightaware
slug: flightaware-domain-security
source_filename: flightaware-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flightaware.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 20:17:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: aeroapi.flightaware.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 16 15:23:27 2027 GMT\n  hsts: null\ndomains:\n- domain: flightaware.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flightaware/security/flightaware-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Aviation
- Flights
- Flight Tracking
- Mapping
- Radar
- Satellite
- Traffic Control
---
