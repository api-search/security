---
api_specs:
- filename: growsurf-com-affiliate-programs-api-openapi.yml
  format: yaml
  label: GrowSurf Affiliate Programs API
  slug: growsurf-com-affiliate-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-affiliate-programs-api-openapi.yml
- filename: growsurf-com-analytics-api-openapi.yml
  format: yaml
  label: GrowSurf Analytics API
  slug: growsurf-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-analytics-api-openapi.yml
- filename: growsurf-com-campaign-webhooks-api-openapi.yml
  format: yaml
  label: GrowSurf Campaign Webhooks API
  slug: growsurf-com-campaign-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-campaign-webhooks-api-openapi.yml
- filename: growsurf-com-campaigns-api-openapi.yml
  format: yaml
  label: GrowSurf Campaigns API
  slug: growsurf-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-campaigns-api-openapi.yml
- filename: growsurf-com-participant-rewards-api-openapi.yml
  format: yaml
  label: GrowSurf Participant Rewards API
  slug: growsurf-com-participant-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-participant-rewards-api-openapi.yml
- filename: growsurf-com-participants-api-openapi.yml
  format: yaml
  label: GrowSurf Participants API
  slug: growsurf-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-participants-api-openapi.yml
- filename: growsurf-com-referrals-and-invites-api-openapi.yml
  format: yaml
  label: GrowSurf Referrals and Invites API
  slug: growsurf-com-referrals-and-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-referrals-and-invites-api-openapi.yml
- filename: growsurf-com-teams-api-openapi.yml
  format: yaml
  label: GrowSurf Teams API
  slug: growsurf-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/growsurf-com/openapi/growsurf-com-teams-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: growsurf.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - postman
  - slack
hosts:
- cert_expires: Jan 26 11:25:00 2027 GMT
  host: growsurf.com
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
- cert_expires: Feb 17 15:20:34 2027 GMT
  host: api.growsurf.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GrowSurf Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrowSurf, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: GrowSurf
provider_slug: growsurf-com
slug: growsurf-com-domain-security
source_filename: growsurf-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: growsurf.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 11:25:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.growsurf.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 15:20:34 2027 GMT\n  hsts: null\ndomains:\n- domain: growsurf.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - postman\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growsurf-com/security/growsurf-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Referrals
- Marketing
- Software-as-a-Service
- Healthcare
- Fintech
- Company
---
