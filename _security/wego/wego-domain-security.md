---
api_specs:
- filename: wego-countries-api-openapi.yml
  format: yaml
  label: Wego Countries API
  slug: wego-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-countries-api-openapi.yml
- filename: wego-feedback-api-openapi.yml
  format: yaml
  label: Wego Feedback API
  slug: wego-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-feedback-api-openapi.yml
- filename: wego-flights-api-openapi.yml
  format: yaml
  label: Wego Flights API
  slug: wego-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-flights-api-openapi.yml
- filename: wego-health-api-openapi.yml
  format: yaml
  label: Wego Health API
  slug: wego-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-health-api-openapi.yml
- filename: wego-hotels-api-openapi.yml
  format: yaml
  label: Wego Hotels API
  slug: wego-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-hotels-api-openapi.yml
- filename: wego-places-api-openapi.yml
  format: yaml
  label: Wego Places API
  slug: wego-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-places-api-openapi.yml
- filename: wego-user-api-openapi.yml
  format: yaml
  label: Wego User API
  slug: wego-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wego.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - amazon-ses
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jan 31 08:01:13 2027 GMT
  host: www.wego.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: developers.wego.com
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
- cert_expires: Jan 31 08:01:13 2027 GMT
  host: affiliate-api.wego.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wego Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wego, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wego
provider_slug: wego
slug: wego-domain-security
source_filename: wego-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wego.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:01:13 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: developers.wego.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: affiliate-api.wego.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 08:01:13 2027 GMT\n  hsts: null\ndomains:\n- domain: wego.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wego/security/wego-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Flights
- Hotels
- Metasearch
- Booking
- Agent-Native
- Tourism
- Search
---
