---
api_specs:
- filename: geocitation-audits-api-openapi.yml
  format: yaml
  label: GEOCitation Audits API
  slug: geocitation-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-audits-api-openapi.yml
- filename: geocitation-gdpr-api-openapi.yml
  format: yaml
  label: GEOCitation Gdpr API
  slug: geocitation-gdpr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-gdpr-api-openapi.yml
- filename: geocitation-health-api-openapi.yml
  format: yaml
  label: GEOCitation Health API
  slug: geocitation-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-health-api-openapi.yml
- filename: geocitation-meta-api-openapi.yml
  format: yaml
  label: GEOCitation Meta API
  slug: geocitation-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-meta-api-openapi.yml
- filename: geocitation-opt-out-api-openapi.yml
  format: yaml
  label: GEOCitation Opt Out API
  slug: geocitation-opt-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-opt-out-api-openapi.yml
- filename: geocitation-usage-api-openapi.yml
  format: yaml
  label: GEOCitation Usage API
  slug: geocitation-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-usage-api-openapi.yml
- filename: geocitation-agent-tasks-api-openapi.yml
  format: yaml
  label: GEOCitation Agent Tasks API
  slug: geocitation-agent-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-agent-tasks-api-openapi.yml
- filename: geocitation-agents-api-openapi.yml
  format: yaml
  label: GEOCitation Agents API
  slug: geocitation-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-agents-api-openapi.yml
- filename: geocitation-campaigns-api-openapi.yml
  format: yaml
  label: GEOCitation Campaigns API
  slug: geocitation-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-campaigns-api-openapi.yml
- filename: geocitation-crawler-traffic-api-openapi.yml
  format: yaml
  label: GEOCitation Crawler Traffic API
  slug: geocitation-crawler-traffic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-crawler-traffic-api-openapi.yml
- filename: geocitation-google-auth-api-openapi.yml
  format: yaml
  label: GEOCitation Google Auth API
  slug: geocitation-google-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-google-auth-api-openapi.yml
- filename: geocitation-report-pptx-api-openapi.yml
  format: yaml
  label: GEOCitation Report Pptx API
  slug: geocitation-report-pptx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-report-pptx-api-openapi.yml
- filename: geocitation-user-agents-api-openapi.yml
  format: yaml
  label: GEOCitation User Agents API
  slug: geocitation-user-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geocitation/openapi/geocitation-user-agents-api-openapi.yml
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
  domain: geocitation.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 23:01:35 2027 GMT
  host: www.geocitation.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 09:58:17 2027 GMT
  host: api.geocitation.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GEOCitation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GEOCitation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GEOCitation
provider_slug: geocitation
slug: geocitation-domain-security
source_filename: geocitation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geocitation.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:01:35 2027 GMT\n  hsts: false\n- host: api.geocitation.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 09:58:17 2027 GMT\n  hsts: null\ndomains:\n- domain: geocitation.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geocitation/security/geocitation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- Geo
- Answer Engine Optimization
- AI Search Visibility
- Content Intelligence
- Competitive Intelligence
- Marketing
- MarTech
- White Label
- Agency Tooling
- Web Data & Analytics
---
