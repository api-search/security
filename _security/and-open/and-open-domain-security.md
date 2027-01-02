---
api_specs:
- filename: and-open-campaigns-api-openapi.yml
  format: yaml
  label: '&Open Campaigns API'
  slug: and-open-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-campaigns-api-openapi.yml
- filename: and-open-cost-centres-api-openapi.yml
  format: yaml
  label: '&Open Cost centres API'
  slug: and-open-cost-centres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-cost-centres-api-openapi.yml
- filename: and-open-discovery-api-openapi.yml
  format: yaml
  label: '&Open Discovery API'
  slug: and-open-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-discovery-api-openapi.yml
- filename: and-open-gift-requests-api-openapi.yml
  format: yaml
  label: '&Open Gift Requests API'
  slug: and-open-gift-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-gift-requests-api-openapi.yml
- filename: and-open-purchase-orders-api-openapi.yml
  format: yaml
  label: '&Open Purchase orders API'
  slug: and-open-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-purchase-orders-api-openapi.yml
- filename: and-open-themes-api-openapi.yml
  format: yaml
  label: '&Open Themes API'
  slug: and-open-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-themes-api-openapi.yml
- filename: and-open-users-api-openapi.yml
  format: yaml
  label: '&Open Users API'
  slug: and-open-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-users-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: andopen.co
  spf: true
hosts:
- cert_expires: Feb 23 04:27:39 2027 GMT
  host: andopen.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: '&Open Domain Security'
name_suffix: Domain Security
overview: 'Domain security posture for &Open, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: '&Open'
provider_slug: and-open
slug: and-open-domain-security
source_filename: and-open-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: andopen.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:27:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: andopen.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/and-open/security/and-open-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Gifting
- Corporate Gifting
- Employee Engagement
- Customer Engagement
- Rewards
- REST API
- Webhook
---
