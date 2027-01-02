---
api_specs:
- filename: voteship-app-activity-api-openapi.yml
  format: yaml
  label: VoteShip Activity API
  slug: voteship-app-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-activity-api-openapi.yml
- filename: voteship-app-ai-api-openapi.yml
  format: yaml
  label: VoteShip AI API
  slug: voteship-app-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-ai-api-openapi.yml
- filename: voteship-app-analytics-api-openapi.yml
  format: yaml
  label: VoteShip Analytics API
  slug: voteship-app-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-analytics-api-openapi.yml
- filename: voteship-app-import-api-openapi.yml
  format: yaml
  label: VoteShip Import API
  slug: voteship-app-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-import-api-openapi.yml
- filename: voteship-app-integrations-api-openapi.yml
  format: yaml
  label: VoteShip Integrations API
  slug: voteship-app-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-integrations-api-openapi.yml
- filename: voteship-app-posts-api-openapi.yml
  format: yaml
  label: VoteShip Posts API
  slug: voteship-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-posts-api-openapi.yml
- filename: voteship-app-releases-api-openapi.yml
  format: yaml
  label: VoteShip Releases API
  slug: voteship-app-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-releases-api-openapi.yml
- filename: voteship-app-roadmap-api-openapi.yml
  format: yaml
  label: VoteShip Roadmap API
  slug: voteship-app-roadmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-roadmap-api-openapi.yml
- filename: voteship-app-tags-api-openapi.yml
  format: yaml
  label: VoteShip Tags API
  slug: voteship-app-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-tags-api-openapi.yml
- filename: voteship-app-users-api-openapi.yml
  format: yaml
  label: VoteShip Users API
  slug: voteship-app-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-users-api-openapi.yml
- filename: voteship-app-voteship-api-api-openapi.yml
  format: yaml
  label: VoteShip VoteShip API
  slug: voteship-app-voteship-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voteship-app/openapi/voteship-app-voteship-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: voteship.app
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 04:17:01 2027 GMT
  host: voteship.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 12:31:21 2027 GMT
  host: app.voteship.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VoteShip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoteShip, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VoteShip
provider_slug: voteship-app
slug: voteship-app-domain-security
source_filename: voteship-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voteship.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:17:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.voteship.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 12:31:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: voteship.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/voteship-app/security/voteship-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Feedback
- Product Management
- Software-as-a-Service
- Feature Prioritization
---
