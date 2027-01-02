---
api_specs:
- filename: planetscale-backups-api-openapi.yml
  format: yaml
  label: planetscale Backups API
  slug: planetscale-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-backups-api-openapi.yml
- filename: planetscale-billing-api-openapi.yml
  format: yaml
  label: planetscale Billing API
  slug: planetscale-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-billing-api-openapi.yml
- filename: planetscale-bouncers-api-openapi.yml
  format: yaml
  label: planetscale Bouncers API
  slug: planetscale-bouncers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-bouncers-api-openapi.yml
- filename: planetscale-branches-api-openapi.yml
  format: yaml
  label: planetscale Branches API
  slug: planetscale-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-branches-api-openapi.yml
- filename: planetscale-cluster-sizes-api-openapi.yml
  format: yaml
  label: planetscale Cluster Sizes API
  slug: planetscale-cluster-sizes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-cluster-sizes-api-openapi.yml
- filename: planetscale-databases-api-openapi.yml
  format: yaml
  label: planetscale Databases API
  slug: planetscale-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-databases-api-openapi.yml
- filename: planetscale-deploy-requests-api-openapi.yml
  format: yaml
  label: planetscale Deploy Requests API
  slug: planetscale-deploy-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-deploy-requests-api-openapi.yml
- filename: planetscale-ip-restrictions-api-openapi.yml
  format: yaml
  label: planetscale IP Restrictions API
  slug: planetscale-ip-restrictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-ip-restrictions-api-openapi.yml
- filename: planetscale-organization-members-api-openapi.yml
  format: yaml
  label: planetscale Organization Members API
  slug: planetscale-organization-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-organization-members-api-openapi.yml
- filename: planetscale-organizations-api-openapi.yml
  format: yaml
  label: planetscale Organizations API
  slug: planetscale-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-organizations-api-openapi.yml
- filename: planetscale-passwords-api-openapi.yml
  format: yaml
  label: planetscale Passwords API
  slug: planetscale-passwords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-passwords-api-openapi.yml
- filename: planetscale-query-patterns-api-openapi.yml
  format: yaml
  label: planetscale Query Patterns API
  slug: planetscale-query-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-query-patterns-api-openapi.yml
- filename: planetscale-roles-api-openapi.yml
  format: yaml
  label: planetscale Roles API
  slug: planetscale-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-roles-api-openapi.yml
- filename: planetscale-schema-recommendations-api-openapi.yml
  format: yaml
  label: planetscale Schema Recommendations API
  slug: planetscale-schema-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-schema-recommendations-api-openapi.yml
- filename: planetscale-service-tokens-api-openapi.yml
  format: yaml
  label: planetscale Service Tokens API
  slug: planetscale-service-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-service-tokens-api-openapi.yml
- filename: planetscale-teams-api-openapi.yml
  format: yaml
  label: planetscale Teams API
  slug: planetscale-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-teams-api-openapi.yml
- filename: planetscale-webhooks-api-openapi.yml
  format: yaml
  label: planetscale Webhooks API
  slug: planetscale-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planetscale/openapi/planetscale-webhooks-api-openapi.yml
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
  domain: planetscale.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 16 08:35:25 2027 GMT
  host: planetscale.com
  hsts: false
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
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: api.planetscale.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api-docs.planetscale.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Planetscale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Planetscale, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Planetscale
provider_slug: planetscale
slug: planetscale-domain-security
source_filename: planetscale-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: planetscale.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 08:35:25 2027 GMT\n  hsts: false\n- host: api.planetscale.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-docs.planetscale.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: planetscale.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planetscale/security/planetscale-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- MySQL
- PostgreSQL
- Serverless
- Vitess
- Cloud Hosting
- Developer Tools
- CLI
---
