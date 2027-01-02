---
api_specs:
- filename: leandata-availability-api-openapi.yml
  format: yaml
  label: LeanData 🗓️ Availability API
  slug: leandata-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-availability-api-openapi.yml
- filename: leandata-legacy-still-supported-api-openapi.yml
  format: yaml
  label: LeanData Legacy (still supported) API
  slug: leandata-legacy-still-supported-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-legacy-still-supported-api-openapi.yml
- filename: leandata-matching-api-openapi.yml
  format: yaml
  label: LeanData Matching API
  slug: leandata-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-matching-api-openapi.yml
- filename: leandata-meetings-create-api-openapi.yml
  format: yaml
  label: LeanData 📆 Meetings > Create API
  slug: leandata-meetings-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-meetings-create-api-openapi.yml
- filename: leandata-meetings-manage-api-openapi.yml
  format: yaml
  label: LeanData 📆 Meetings > Manage API
  slug: leandata-meetings-manage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-meetings-manage-api-openapi.yml
- filename: leandata-meetings-retrieve-api-openapi.yml
  format: yaml
  label: LeanData 📆 Meetings > Retrieve API
  slug: leandata-meetings-retrieve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-meetings-retrieve-api-openapi.yml
- filename: leandata-one-time-routing-api-openapi.yml
  format: yaml
  label: LeanData One Time Routing API
  slug: leandata-one-time-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-one-time-routing-api-openapi.yml
- filename: leandata-retrieve-routing-graphs-information-api-openapi.yml
  format: yaml
  label: LeanData Retrieve Routing Graphs Information API
  slug: leandata-retrieve-routing-graphs-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-retrieve-routing-graphs-information-api-openapi.yml
- filename: leandata-scheduling-inputs-api-openapi.yml
  format: yaml
  label: LeanData 🧠 Scheduling Inputs API
  slug: leandata-scheduling-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leandata/openapi/leandata-scheduling-inputs-api-openapi.yml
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
  domain: leandata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - postman
hosts:
- cert_expires: Feb  8 20:07:34 2027 GMT
  host: www.leandata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 03:52:21 2027 GMT
  host: docs.leandata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: api.leandata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeanData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeanData, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: LeanData
provider_slug: leandata
slug: leandata-domain-security
source_filename: leandata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.leandata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 20:07:34 2027 GMT\n  hsts: false\n- host: docs.leandata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:52:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.leandata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: leandata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leandata/security/leandata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Revenue Operations
- Lead Routing
- Lead to Account Matching
- Salesforce
- Sales Engagement
- Sales Productivity
- Marketing Operations
- Scheduling
- Meeting Booking
- Account Based Marketing
- Buying Groups
- Signal-Orchestration
- Go-To-Market
- CRM
- App Exchange
---
