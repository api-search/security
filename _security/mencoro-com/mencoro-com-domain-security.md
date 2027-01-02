---
api_specs:
- filename: mencoro-com-account-api-openapi.yml
  format: yaml
  label: Mencoro Account API
  slug: mencoro-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-account-api-openapi.yml
- filename: mencoro-com-analytics-api-openapi.yml
  format: yaml
  label: Mencoro Analytics API
  slug: mencoro-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-analytics-api-openapi.yml
- filename: mencoro-com-billing-api-openapi.yml
  format: yaml
  label: Mencoro Billing API
  slug: mencoro-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-billing-api-openapi.yml
- filename: mencoro-com-captures-api-openapi.yml
  format: yaml
  label: Mencoro Captures API
  slug: mencoro-com-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-captures-api-openapi.yml
- filename: mencoro-com-clusters-api-openapi.yml
  format: yaml
  label: Mencoro Clusters API
  slug: mencoro-com-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-clusters-api-openapi.yml
- filename: mencoro-com-discovery-api-openapi.yml
  format: yaml
  label: Mencoro Discovery API
  slug: mencoro-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-discovery-api-openapi.yml
- filename: mencoro-com-invitations-api-openapi.yml
  format: yaml
  label: Mencoro Invitations API
  slug: mencoro-com-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-invitations-api-openapi.yml
- filename: mencoro-com-jobs-api-openapi.yml
  format: yaml
  label: Mencoro Jobs API
  slug: mencoro-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-jobs-api-openapi.yml
- filename: mencoro-com-members-api-openapi.yml
  format: yaml
  label: Mencoro Members API
  slug: mencoro-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-members-api-openapi.yml
- filename: mencoro-com-organization-operations-api-openapi.yml
  format: yaml
  label: Mencoro Organization operations API
  slug: mencoro-com-organization-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-organization-operations-api-openapi.yml
- filename: mencoro-com-organizations-api-openapi.yml
  format: yaml
  label: Mencoro Organizations API
  slug: mencoro-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-organizations-api-openapi.yml
- filename: mencoro-com-projects-api-openapi.yml
  format: yaml
  label: Mencoro Projects API
  slug: mencoro-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-projects-api-openapi.yml
- filename: mencoro-com-tracked-queries-api-openapi.yml
  format: yaml
  label: Mencoro Tracked Queries API
  slug: mencoro-com-tracked-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mencoro-com/openapi/mencoro-com-tracked-queries-api-openapi.yml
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
  domain: mencoro.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 21:10:51 2027 GMT
  host: mencoro.com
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
- cert_expires: Feb 26 21:10:51 2027 GMT
  host: api.mencoro.com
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
name: Mencoro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mencoro, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Mencoro
provider_slug: mencoro-com
slug: mencoro-com-domain-security
source_filename: mencoro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mencoro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:10:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.mencoro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 21:10:51 2027 GMT\n  hsts: null\ndomains:\n- domain: mencoro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mencoro-com/security/mencoro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Brand Monitoring
- Search Visibility
- SEO
- Analytics
---
