---
api_specs:
- filename: getleads-io-email-api-openapi.yml
  format: yaml
  label: GetLeads Email API
  slug: getleads-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-email-api-openapi.yml
- filename: getleads-io-enrich-api-openapi.yml
  format: yaml
  label: GetLeads Enrich API
  slug: getleads-io-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-enrich-api-openapi.yml
- filename: getleads-io-followers-api-openapi.yml
  format: yaml
  label: GetLeads Followers API
  slug: getleads-io-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-followers-api-openapi.yml
- filename: getleads-io-jobs-api-openapi.yml
  format: yaml
  label: GetLeads Jobs API
  slug: getleads-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-jobs-api-openapi.yml
- filename: getleads-io-lookup-api-openapi.yml
  format: yaml
  label: GetLeads Lookup API
  slug: getleads-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-lookup-api-openapi.yml
- filename: getleads-io-profile-monitoring-api-openapi.yml
  format: yaml
  label: GetLeads Profile Monitoring API
  slug: getleads-io-profile-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-profile-monitoring-api-openapi.yml
- filename: getleads-io-search-api-openapi.yml
  format: yaml
  label: GetLeads Search API
  slug: getleads-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-search-api-openapi.yml
- filename: getleads-io-signals-api-openapi.yml
  format: yaml
  label: GetLeads Signals API
  slug: getleads-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-signals-api-openapi.yml
- filename: getleads-io-social-engagement-api-openapi.yml
  format: yaml
  label: GetLeads Social Engagement API
  slug: getleads-io-social-engagement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-social-engagement-api-openapi.yml
- filename: getleads-io-usage-api-openapi.yml
  format: yaml
  label: GetLeads Usage API
  slug: getleads-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-usage-api-openapi.yml
- filename: getleads-io-zeroclick-api-openapi.yml
  format: yaml
  label: GetLeads Zeroclick API
  slug: getleads-io-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getleads-io/openapi/getleads-io-zeroclick-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getleads.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 31 02:21:40 2027 GMT
  host: getleads.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GetLeads Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GetLeads, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GetLeads
provider_slug: getleads-io
slug: getleads-io-domain-security
source_filename: getleads-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getleads.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 02:21:40 2027 GMT\n  hsts: false\ndomains:\n- domain: getleads.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getleads-io/security/getleads-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- B2B Data
- Lead Generation
- Contact Data
- Data Enrichment
- Sales Intelligence
- MCP
- Agent-Native
- Email Verification
- Signals
---
