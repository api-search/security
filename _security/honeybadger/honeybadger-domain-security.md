---
api_specs:
- filename: honeybadger-webhooks-asyncapi.yml
  format: yaml
  label: Honeybadger Outbound Webhook Notifications
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/honeybadger/refs/heads/main/asyncapi/honeybadger-webhooks-asyncapi.yml
- filename: honeybadger-check-in-api-openapi.yml
  format: yaml
  label: Honeybadger Check In API
  slug: honeybadger-check-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-check-in-api-openapi.yml
- filename: honeybadger-deploys-api-openapi.yml
  format: yaml
  label: Honeybadger Deploys API
  slug: honeybadger-deploys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-deploys-api-openapi.yml
- filename: honeybadger-events-api-openapi.yml
  format: yaml
  label: Honeybadger Events API
  slug: honeybadger-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-events-api-openapi.yml
- filename: honeybadger-notices-api-openapi.yml
  format: yaml
  label: Honeybadger Notices API
  slug: honeybadger-notices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-notices-api-openapi.yml
- filename: honeybadger-projects-api-openapi.yml
  format: yaml
  label: Honeybadger Projects API
  slug: honeybadger-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-projects-api-openapi.yml
- filename: honeybadger-source-maps-api-openapi.yml
  format: yaml
  label: Honeybadger Source Maps API
  slug: honeybadger-source-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/honeybadger/openapi/honeybadger-source-maps-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: honeybadger.io
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 18:43:47 2027 GMT
  host: www.honeybadger.io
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
- cert_expires: Feb  3 09:03:40 2027 GMT
  host: docs.honeybadger.io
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
- cert_expires: May 15 23:59:59 2027 GMT
  host: api.honeybadger.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Honeybadger Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Honeybadger, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Honeybadger
provider_slug: honeybadger
slug: honeybadger-domain-security
source_filename: honeybadger-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.honeybadger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:43:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.honeybadger.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 09:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.honeybadger.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: honeybadger.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\
  \n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/honeybadger/security/honeybadger-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Error Monitoring
- Exception Tracking
- Application Performance Monitoring
- Uptime Monitoring
- Cron Monitoring
- Observability
---
