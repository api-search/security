---
api_specs:
- filename: uptimemonitoring-com-account-api-openapi.yml
  format: yaml
  label: Monitive Account API
  slug: uptimemonitoring-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-account-api-openapi.yml
- filename: uptimemonitoring-com-admin-api-openapi.yml
  format: yaml
  label: Monitive Admin API
  slug: uptimemonitoring-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-admin-api-openapi.yml
- filename: uptimemonitoring-com-announcements-api-openapi.yml
  format: yaml
  label: Monitive Announcements API
  slug: uptimemonitoring-com-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-announcements-api-openapi.yml
- filename: uptimemonitoring-com-email-api-openapi.yml
  format: yaml
  label: Monitive Email API
  slug: uptimemonitoring-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-email-api-openapi.yml
- filename: uptimemonitoring-com-events-api-openapi.yml
  format: yaml
  label: Monitive Events API
  slug: uptimemonitoring-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-events-api-openapi.yml
- filename: uptimemonitoring-com-feed-api-openapi.yml
  format: yaml
  label: Monitive Feed API
  slug: uptimemonitoring-com-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-feed-api-openapi.yml
- filename: uptimemonitoring-com-feed-xml-api-openapi.yml
  format: yaml
  label: Monitive Feed.xml API
  slug: uptimemonitoring-com-feed-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-feed-xml-api-openapi.yml
- filename: uptimemonitoring-com-incidents-api-openapi.yml
  format: yaml
  label: Monitive Incidents API
  slug: uptimemonitoring-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-incidents-api-openapi.yml
- filename: uptimemonitoring-com-keys-api-openapi.yml
  format: yaml
  label: Monitive Keys API
  slug: uptimemonitoring-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-keys-api-openapi.yml
- filename: uptimemonitoring-com-monitors-api-openapi.yml
  format: yaml
  label: Monitive Monitors API
  slug: uptimemonitoring-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-monitors-api-openapi.yml
- filename: uptimemonitoring-com-oauth-api-openapi.yml
  format: yaml
  label: Monitive OAuth API
  slug: uptimemonitoring-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-oauth-api-openapi.yml
- filename: uptimemonitoring-com-public-api-openapi.yml
  format: yaml
  label: Monitive Public API
  slug: uptimemonitoring-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-public-api-openapi.yml
- filename: uptimemonitoring-com-push-api-openapi.yml
  format: yaml
  label: Monitive Push API
  slug: uptimemonitoring-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-push-api-openapi.yml
- filename: uptimemonitoring-com-recipients-api-openapi.yml
  format: yaml
  label: Monitive Recipients API
  slug: uptimemonitoring-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-recipients-api-openapi.yml
- filename: uptimemonitoring-com-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Monitive Webhook Deliveries API
  slug: uptimemonitoring-com-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uptimemonitoring-com/openapi/uptimemonitoring-com-webhook-deliveries-api-openapi.yml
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
  domain: uptimemonitoring.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 10:09:26 2027 GMT
  host: uptimemonitoring.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 20:30:47 2027 GMT
  host: api.uptimemonitoring.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Monitive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Monitive, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Monitive
provider_slug: uptimemonitoring-com
slug: uptimemonitoring-com-domain-security
source_filename: uptimemonitoring-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uptimemonitoring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 10:09:26 2027 GMT\n  hsts: false\n- host: api.uptimemonitoring.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:30:47 2027 GMT\n  hsts: null\ndomains:\n- domain: uptimemonitoring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uptimemonitoring-com/security/uptimemonitoring-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Uptime Monitoring
- API-First
- Developer Tools
- Observability
- Software-as-a-Service
---
