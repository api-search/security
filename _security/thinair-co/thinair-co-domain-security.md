---
api_specs:
- filename: thinair-co-account-api-openapi.yml
  format: yaml
  label: thinair-co Account API
  slug: thinair-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-account-api-openapi.yml
- filename: thinair-co-billing-api-openapi.yml
  format: yaml
  label: thinair-co Billing API
  slug: thinair-co-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-billing-api-openapi.yml
- filename: thinair-co-conditions-api-openapi.yml
  format: yaml
  label: thinair-co Conditions API
  slug: thinair-co-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-conditions-api-openapi.yml
- filename: thinair-co-connections-api-openapi.yml
  format: yaml
  label: thinair-co Connections API
  slug: thinair-co-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-connections-api-openapi.yml
- filename: thinair-co-geocoding-api-openapi.yml
  format: yaml
  label: thinair-co Geocoding API
  slug: thinair-co-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-geocoding-api-openapi.yml
- filename: thinair-co-geofences-api-openapi.yml
  format: yaml
  label: thinair-co Geofences API
  slug: thinair-co-geofences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-geofences-api-openapi.yml
- filename: thinair-co-intersections-api-openapi.yml
  format: yaml
  label: thinair-co Intersections API
  slug: thinair-co-intersections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-intersections-api-openapi.yml
- filename: thinair-co-learning-api-openapi.yml
  format: yaml
  label: thinair-co Learning API
  slug: thinair-co-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-learning-api-openapi.yml
- filename: thinair-co-migrations-api-openapi.yml
  format: yaml
  label: thinair-co Migrations API
  slug: thinair-co-migrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-migrations-api-openapi.yml
- filename: thinair-co-places-api-openapi.yml
  format: yaml
  label: thinair-co Places API
  slug: thinair-co-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-places-api-openapi.yml
- filename: thinair-co-query-api-openapi.yml
  format: yaml
  label: thinair-co Query API
  slug: thinair-co-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-query-api-openapi.yml
- filename: thinair-co-routing-api-openapi.yml
  format: yaml
  label: thinair-co Routing API
  slug: thinair-co-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-routing-api-openapi.yml
- filename: thinair-co-tables-api-openapi.yml
  format: yaml
  label: thinair-co Tables API
  slug: thinair-co-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thinair-co/openapi/thinair-co-tables-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.thinair.co
    published: true
  dnssec: true
  dnssec_validated: true
  domain: thinair.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  6 11:15:52 2027 GMT
  host: thinair.co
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
- cert_expires: Mar  6 10:59:17 2027 GMT
  host: www.thinair.co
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
- cert_expires: Feb 26 21:37:16 2027 GMT
  host: geo.thinair.co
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
name: thinair-co Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for thinair-co, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: thinair-co
provider_slug: thinair-co
slug: thinair-co-domain-security
source_filename: thinair-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thinair.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:15:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.thinair.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:59:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: geo.thinair.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:37:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thinair.co\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"ssl.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.thinair.co\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/thinair-co/security/thinair-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fleet Management
- Telematics
- Logistics
- Compliance
---
