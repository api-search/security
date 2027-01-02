---
api_specs:
- filename: neonone-accounts-api-openapi.yml
  format: yaml
  label: Neon One Accounts API
  slug: neonone-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-accounts-api-openapi.yml
- filename: neonone-campaigns-api-openapi.yml
  format: yaml
  label: Neon One Campaigns API
  slug: neonone-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-campaigns-api-openapi.yml
- filename: neonone-custom-fields-api-openapi.yml
  format: yaml
  label: Neon One Custom Fields API
  slug: neonone-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-custom-fields-api-openapi.yml
- filename: neonone-donations-api-openapi.yml
  format: yaml
  label: Neon One Donations API
  slug: neonone-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-donations-api-openapi.yml
- filename: neonone-events-api-openapi.yml
  format: yaml
  label: Neon One Events API
  slug: neonone-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-events-api-openapi.yml
- filename: neonone-households-api-openapi.yml
  format: yaml
  label: Neon One Households API
  slug: neonone-households-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-households-api-openapi.yml
- filename: neonone-memberships-api-openapi.yml
  format: yaml
  label: Neon One Memberships API
  slug: neonone-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-memberships-api-openapi.yml
- filename: neonone-orders-api-openapi.yml
  format: yaml
  label: Neon One Orders API
  slug: neonone-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-orders-api-openapi.yml
- filename: neonone-properties-api-openapi.yml
  format: yaml
  label: Neon One Properties API
  slug: neonone-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-properties-api-openapi.yml
- filename: neonone-store-api-openapi.yml
  format: yaml
  label: Neon One Store API
  slug: neonone-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-store-api-openapi.yml
- filename: neonone-volunteers-api-openapi.yml
  format: yaml
  label: Neon One Volunteers API
  slug: neonone-volunteers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-volunteers-api-openapi.yml
- filename: neonone-webhooks-api-openapi.yml
  format: yaml
  label: Neon One Webhooks API
  slug: neonone-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neonone/openapi/neonone-webhooks-api-openapi.yml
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
  domain: neonone.com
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
  - facebook
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neoncrm.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 28 07:43:01 2027 GMT
  host: neonone.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 15:21:00 2027 GMT
  host: developer.neoncrm.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.neoncrm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Neon One Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neon One, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Neon One
provider_slug: neonone
slug: neonone-domain-security
source_filename: neonone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neonone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:43:01 2027 GMT\n  hsts: false\n- host: developer.neoncrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 15:21:00 2027 GMT\n  hsts: false\n- host: api.neoncrm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: neonone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: neoncrm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neonone/security/neonone-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Non-Profit
- CRM
- Fundraising
- Donor Management
- Membership Management
- Event
---
