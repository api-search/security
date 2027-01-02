---
api_specs:
- filename: mentio-dev-alerts-api-openapi.yml
  format: yaml
  label: mentio-dev Alerts API
  slug: mentio-dev-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-alerts-api-openapi.yml
- filename: mentio-dev-analytics-api-openapi.yml
  format: yaml
  label: mentio-dev Analytics API
  slug: mentio-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-analytics-api-openapi.yml
- filename: mentio-dev-api-keys-api-openapi.yml
  format: yaml
  label: mentio-dev API keys API
  slug: mentio-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-api-keys-api-openapi.yml
- filename: mentio-dev-attention-api-openapi.yml
  format: yaml
  label: mentio-dev Attention API
  slug: mentio-dev-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-attention-api-openapi.yml
- filename: mentio-dev-auth-api-openapi.yml
  format: yaml
  label: mentio-dev Auth API
  slug: mentio-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-auth-api-openapi.yml
- filename: mentio-dev-billing-api-openapi.yml
  format: yaml
  label: mentio-dev Billing API
  slug: mentio-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-billing-api-openapi.yml
- filename: mentio-dev-company-api-openapi.yml
  format: yaml
  label: mentio-dev Company API
  slug: mentio-dev-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-company-api-openapi.yml
- filename: mentio-dev-feeds-api-openapi.yml
  format: yaml
  label: mentio-dev Feeds API
  slug: mentio-dev-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-feeds-api-openapi.yml
- filename: mentio-dev-filters-api-openapi.yml
  format: yaml
  label: mentio-dev Filters API
  slug: mentio-dev-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-filters-api-openapi.yml
- filename: mentio-dev-groups-api-openapi.yml
  format: yaml
  label: mentio-dev Groups API
  slug: mentio-dev-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-groups-api-openapi.yml
- filename: mentio-dev-keywords-api-openapi.yml
  format: yaml
  label: mentio-dev Keywords API
  slug: mentio-dev-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-keywords-api-openapi.yml
- filename: mentio-dev-members-api-openapi.yml
  format: yaml
  label: mentio-dev Members API
  slug: mentio-dev-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-members-api-openapi.yml
- filename: mentio-dev-mentions-api-openapi.yml
  format: yaml
  label: mentio-dev Mentions API
  slug: mentio-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-mentions-api-openapi.yml
- filename: mentio-dev-people-api-openapi.yml
  format: yaml
  label: mentio-dev People API
  slug: mentio-dev-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-people-api-openapi.yml
- filename: mentio-dev-segments-api-openapi.yml
  format: yaml
  label: mentio-dev Segments API
  slug: mentio-dev-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-segments-api-openapi.yml
- filename: mentio-dev-system-api-openapi.yml
  format: yaml
  label: mentio-dev System API
  slug: mentio-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-system-api-openapi.yml
- filename: mentio-dev-usage-api-openapi.yml
  format: yaml
  label: mentio-dev Usage API
  slug: mentio-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-usage-api-openapi.yml
- filename: mentio-dev-views-api-openapi.yml
  format: yaml
  label: mentio-dev Views API
  slug: mentio-dev-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentio-dev/openapi/mentio-dev-views-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: mentio.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: mentio.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 13:25:11 2027 GMT
  host: mentio.dev
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 28 13:25:11 2027 GMT
  host: docs.mentio.dev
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
- cert_expires: Feb 27 18:10:13 2027 GMT
  host: api.mentio.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: mentio-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mentio-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: mentio-dev
provider_slug: mentio-dev
slug: mentio-dev-domain-security
source_filename: mentio-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mentio.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:25:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.mentio.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 13:25:11 2027 GMT\n  hsts: false\n- host: api.mentio.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 18:10:13 2027 GMT\n  hsts: false\ndomains:\n- domain: mentio.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mentio.dev\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/mentio-dev/security/mentio-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Social Listening
- AI Integration
- SDK
- Real-Time Monitoring
---
