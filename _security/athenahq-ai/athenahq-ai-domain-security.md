---
api_specs:
- filename: athenahq-ai-ai-access-api-openapi.yml
  format: yaml
  label: AthenaHQ AI Access API
  slug: athenahq-ai-ai-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-ai-access-api-openapi.yml
- filename: athenahq-ai-ai-search-value-api-openapi.yml
  format: yaml
  label: AthenaHQ AI Search Value API
  slug: athenahq-ai-ai-search-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-ai-search-value-api-openapi.yml
- filename: athenahq-ai-analytics-api-openapi.yml
  format: yaml
  label: AthenaHQ Analytics API
  slug: athenahq-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-analytics-api-openapi.yml
- filename: athenahq-ai-attributes-api-openapi.yml
  format: yaml
  label: AthenaHQ Attributes API
  slug: athenahq-ai-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-attributes-api-openapi.yml
- filename: athenahq-ai-basics-api-openapi.yml
  format: yaml
  label: AthenaHQ Basics API
  slug: athenahq-ai-basics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-basics-api-openapi.yml
- filename: athenahq-ai-billing-api-openapi.yml
  format: yaml
  label: AthenaHQ Billing API
  slug: athenahq-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-billing-api-openapi.yml
- filename: athenahq-ai-content-api-openapi.yml
  format: yaml
  label: AthenaHQ Content API
  slug: athenahq-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-content-api-openapi.yml
- filename: athenahq-ai-groups-api-openapi.yml
  format: yaml
  label: AthenaHQ Groups API
  slug: athenahq-ai-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-groups-api-openapi.yml
- filename: athenahq-ai-knowledge-base-api-openapi.yml
  format: yaml
  label: AthenaHQ Knowledge Base API
  slug: athenahq-ai-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-knowledge-base-api-openapi.yml
- filename: athenahq-ai-metrics-api-openapi.yml
  format: yaml
  label: AthenaHQ Metrics API
  slug: athenahq-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-metrics-api-openapi.yml
- filename: athenahq-ai-pitch-workspace-api-openapi.yml
  format: yaml
  label: AthenaHQ Pitch Workspace API
  slug: athenahq-ai-pitch-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-pitch-workspace-api-openapi.yml
- filename: athenahq-ai-seo-recommendations-api-openapi.yml
  format: yaml
  label: AthenaHQ SEO Recommendations API
  slug: athenahq-ai-seo-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-seo-recommendations-api-openapi.yml
- filename: athenahq-ai-sources-api-openapi.yml
  format: yaml
  label: AthenaHQ Sources API
  slug: athenahq-ai-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-sources-api-openapi.yml
- filename: athenahq-ai-team-management-api-openapi.yml
  format: yaml
  label: AthenaHQ Team Management API
  slug: athenahq-ai-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athenahq-ai/openapi/athenahq-ai-team-management-api-openapi.yml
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
  domain: athenahq.ai
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Mar  3 11:34:13 2027 GMT
  host: athenahq.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 21:54:07 2027 GMT
  host: docs.athenahq.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 28 00:08:07 2027 GMT
  host: api.athenahq.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AthenaHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AthenaHQ, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AthenaHQ
provider_slug: athenahq-ai
slug: athenahq-ai-domain-security
source_filename: athenahq-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: athenahq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:34:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.athenahq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:54:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.athenahq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:08:07 2027 GMT\n  hsts: null\ndomains:\n- domain: athenahq.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  - microsoft\n  - slack\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/athenahq-ai/security/athenahq-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketing
- Search
- Platform
- Enterprise
---
