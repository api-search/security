---
api_specs:
- filename: wefunder-activity-api-openapi.yml
  format: yaml
  label: Wefunder Activity API
  slug: wefunder-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-activity-api-openapi.yml
- filename: wefunder-attribution-api-openapi.yml
  format: yaml
  label: Wefunder Attribution API
  slug: wefunder-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-attribution-api-openapi.yml
- filename: wefunder-attribution-partners-api-openapi.yml
  format: yaml
  label: Wefunder Attribution Partners API
  slug: wefunder-attribution-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-attribution-partners-api-openapi.yml
- filename: wefunder-attribution-webhooks-api-openapi.yml
  format: yaml
  label: Wefunder Attribution Webhooks API
  slug: wefunder-attribution-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-attribution-webhooks-api-openapi.yml
- filename: wefunder-campaigns-api-openapi.yml
  format: yaml
  label: Wefunder Campaigns API
  slug: wefunder-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-campaigns-api-openapi.yml
- filename: wefunder-explore-api-openapi.yml
  format: yaml
  label: Wefunder Explore API
  slug: wefunder-explore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-explore-api-openapi.yml
- filename: wefunder-intents-api-openapi.yml
  format: yaml
  label: Wefunder Intents API
  slug: wefunder-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-intents-api-openapi.yml
- filename: wefunder-investments-api-openapi.yml
  format: yaml
  label: Wefunder Investments API
  slug: wefunder-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-investments-api-openapi.yml
- filename: wefunder-syndicate-deals-api-openapi.yml
  format: yaml
  label: Wefunder Syndicate Deals API
  slug: wefunder-syndicate-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-syndicate-deals-api-openapi.yml
- filename: wefunder-syndicate-members-api-openapi.yml
  format: yaml
  label: Wefunder Syndicate Members API
  slug: wefunder-syndicate-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-syndicate-members-api-openapi.yml
- filename: wefunder-syndicate-statistics-api-openapi.yml
  format: yaml
  label: Wefunder Syndicate Statistics API
  slug: wefunder-syndicate-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-syndicate-statistics-api-openapi.yml
- filename: wefunder-syndicates-api-openapi.yml
  format: yaml
  label: Wefunder Syndicates API
  slug: wefunder-syndicates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-syndicates-api-openapi.yml
- filename: wefunder-users-api-openapi.yml
  format: yaml
  label: Wefunder Users API
  slug: wefunder-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wefunder/openapi/wefunder-users-api-openapi.yml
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
  domain: wefunder.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 11:05:17 2027 GMT
  host: wefunder.com
  hsts: null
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
- cert_expires: Feb  3 11:05:17 2027 GMT
  host: docs.wefunder.com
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
- cert_expires: Feb  3 11:05:17 2027 GMT
  host: api.wefunder.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wefunder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wefunder, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wefunder
provider_slug: wefunder
slug: wefunder-domain-security
source_filename: wefunder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wefunder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:05:17 2027 GMT\n  hsts: null\n- host: docs.wefunder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:05:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wefunder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:05:17 2027 GMT\n  hsts: null\ndomains:\n- domain: wefunder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wefunder/security/wefunder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Crowdfunding
- Equity Crowdfunding
- Investing
- Fintech
- Startups
- Fundraising
- Syndicates
- Regulation Crowdfunding
---
