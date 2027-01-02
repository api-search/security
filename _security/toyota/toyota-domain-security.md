---
api_specs:
- filename: toyota-climate-api-openapi.yml
  format: yaml
  label: Toyota Climate API
  slug: toyota-climate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-climate-api-openapi.yml
- filename: toyota-electric-api-openapi.yml
  format: yaml
  label: Toyota Electric API
  slug: toyota-electric-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-electric-api-openapi.yml
- filename: toyota-fleet-api-openapi.yml
  format: yaml
  label: Toyota Fleet API
  slug: toyota-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-fleet-api-openapi.yml
- filename: toyota-health-api-openapi.yml
  format: yaml
  label: Toyota Health API
  slug: toyota-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-health-api-openapi.yml
- filename: toyota-history-api-openapi.yml
  format: yaml
  label: Toyota History API
  slug: toyota-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-history-api-openapi.yml
- filename: toyota-location-api-openapi.yml
  format: yaml
  label: Toyota Location API
  slug: toyota-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-location-api-openapi.yml
- filename: toyota-notifications-api-openapi.yml
  format: yaml
  label: Toyota Notifications API
  slug: toyota-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-notifications-api-openapi.yml
- filename: toyota-remote-api-openapi.yml
  format: yaml
  label: Toyota Remote API
  slug: toyota-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-remote-api-openapi.yml
- filename: toyota-status-api-openapi.yml
  format: yaml
  label: Toyota Status API
  slug: toyota-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-status-api-openapi.yml
- filename: toyota-subscriptions-api-openapi.yml
  format: yaml
  label: Toyota Subscriptions API
  slug: toyota-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-subscriptions-api-openapi.yml
- filename: toyota-telemetry-api-openapi.yml
  format: yaml
  label: Toyota Telemetry API
  slug: toyota-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-telemetry-api-openapi.yml
- filename: toyota-trips-api-openapi.yml
  format: yaml
  label: Toyota Trips API
  slug: toyota-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-trips-api-openapi.yml
- filename: toyota-vehicles-api-openapi.yml
  format: yaml
  label: Toyota Vehicles API
  slug: toyota-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toyota/openapi/toyota-vehicles-api-openapi.yml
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
  domain: toyota.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - notion
  - openai
  - twilio
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: www.toyota.com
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
- host: developer-sb.eig.toyota.com
  https: false
  https_record:
    present: false
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: developer.eig.toyota.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Toyota Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toyota, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Toyota
provider_slug: toyota
slug: toyota-domain-security
source_filename: toyota-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.toyota.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer-sb.eig.toyota.com\n  https_record:\n    present: false\n  https: false\n- host: developer.eig.toyota.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: toyota.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - notion\n  - openai\n  - twilio\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toyota/security/toyota-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automobiles
- Cars
- Vehicles
- Connected Vehicles
- Telematics
- Fleet Management
- Electric Vehicles
---
