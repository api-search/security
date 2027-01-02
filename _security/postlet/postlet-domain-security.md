---
api_specs:
- filename: postlet-ad-accounts-api-openapi.yml
  format: yaml
  label: Postlet Ad accounts API
  slug: postlet-ad-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-accounts-api-openapi.yml
- filename: postlet-ad-sets-api-openapi.yml
  format: yaml
  label: Postlet Ad sets API
  slug: postlet-ad-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ad-sets-api-openapi.yml
- filename: postlet-ads-api-openapi.yml
  format: yaml
  label: Postlet Ads API
  slug: postlet-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-ads-api-openapi.yml
- filename: postlet-agents-api-openapi.yml
  format: yaml
  label: Postlet Agents API
  slug: postlet-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-agents-api-openapi.yml
- filename: postlet-audiences-api-openapi.yml
  format: yaml
  label: Postlet Audiences API
  slug: postlet-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-audiences-api-openapi.yml
- filename: postlet-campaigns-api-openapi.yml
  format: yaml
  label: Postlet Campaigns API
  slug: postlet-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-campaigns-api-openapi.yml
- filename: postlet-metrics-api-openapi.yml
  format: yaml
  label: Postlet Metrics API
  slug: postlet-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-metrics-api-openapi.yml
- filename: postlet-recommendations-api-openapi.yml
  format: yaml
  label: Postlet Recommendations API
  slug: postlet-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-recommendations-api-openapi.yml
- filename: postlet-rules-api-openapi.yml
  format: yaml
  label: Postlet Rules API
  slug: postlet-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postlet/openapi/postlet-rules-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: postlet.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 11:37:01 2027 GMT
  host: postlet.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postlet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postlet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Postlet
provider_slug: postlet
slug: postlet-domain-security
source_filename: postlet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postlet.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:37:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: postlet.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postlet/security/postlet-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Advertising
- Marketing
- AI Agents
- Paid Media
- Analytics
- Experimentation
---
