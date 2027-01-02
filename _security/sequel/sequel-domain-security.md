---
api_specs:
- filename: sequel-analytics-api-openapi.yml
  format: yaml
  label: Sequel Analytics API
  slug: sequel-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-analytics-api-openapi.yml
- filename: sequel-client-api-openapi.yml
  format: yaml
  label: Sequel Client API
  slug: sequel-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-client-api-openapi.yml
- filename: sequel-company-api-openapi.yml
  format: yaml
  label: Sequel Company API
  slug: sequel-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-company-api-openapi.yml
- filename: sequel-company-theme-api-openapi.yml
  format: yaml
  label: Sequel company theme API
  slug: sequel-company-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-company-theme-api-openapi.yml
- filename: sequel-company-theme-fonts-api-openapi.yml
  format: yaml
  label: Sequel company theme fonts API
  slug: sequel-company-theme-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-company-theme-fonts-api-openapi.yml
- filename: sequel-company-theme-overrides-api-openapi.yml
  format: yaml
  label: Sequel company theme overrides API
  slug: sequel-company-theme-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-company-theme-overrides-api-openapi.yml
- filename: sequel-event-api-openapi.yml
  format: yaml
  label: Sequel Event API
  slug: sequel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-event-api-openapi.yml
- filename: sequel-event-theme-api-openapi.yml
  format: yaml
  label: Sequel event theme API
  slug: sequel-event-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-event-theme-api-openapi.yml
- filename: sequel-event-theme-overrides-api-openapi.yml
  format: yaml
  label: Sequel event theme overrides API
  slug: sequel-event-theme-overrides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-event-theme-overrides-api-openapi.yml
- filename: sequel-media-api-openapi.yml
  format: yaml
  label: Sequel Media API
  slug: sequel-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-media-api-openapi.yml
- filename: sequel-networking-api-openapi.yml
  format: yaml
  label: Sequel Networking API
  slug: sequel-networking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-networking-api-openapi.yml
- filename: sequel-platform-api-openapi.yml
  format: yaml
  label: Sequel Platform API
  slug: sequel-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequel/openapi/sequel-platform-api-openapi.yml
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
  domain: sequel.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: introvoke.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 26 10:51:03 2027 GMT
  host: sequel.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:21:19 2027 GMT
  host: docs.introvoke.com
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
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: api.introvoke.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sequel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sequel, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sequel
provider_slug: sequel
slug: sequel-domain-security
source_filename: sequel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sequel.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 10:51:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.introvoke.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:21:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.introvoke.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sequel.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: introvoke.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequel/security/sequel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Webinars
- Virtual Events
- Live Streaming
- Video
- Networking
- Marketing
- Event
- Webhook
---
