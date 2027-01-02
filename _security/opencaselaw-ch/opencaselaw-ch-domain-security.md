---
api_specs:
- filename: opencaselaw-ch-admin-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Admin API
  slug: opencaselaw-ch-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-admin-api-openapi.yml
- filename: opencaselaw-ch-analysis-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Analysis API
  slug: opencaselaw-ch-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-analysis-api-openapi.yml
- filename: opencaselaw-ch-billing-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Billing API
  slug: opencaselaw-ch-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-billing-api-openapi.yml
- filename: opencaselaw-ch-case-law-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Case Law API
  slug: opencaselaw-ch-case-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-case-law-api-openapi.yml
- filename: opencaselaw-ch-citation-graph-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Citation Graph API
  slug: opencaselaw-ch-citation-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-citation-graph-api-openapi.yml
- filename: opencaselaw-ch-citation-integrity-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Citation Integrity API
  slug: opencaselaw-ch-citation-integrity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-citation-integrity-api-openapi.yml
- filename: opencaselaw-ch-commentaries-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Commentaries API
  slug: opencaselaw-ch-commentaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-commentaries-api-openapi.yml
- filename: opencaselaw-ch-coverage-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Coverage API
  slug: opencaselaw-ch-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-coverage-api-openapi.yml
- filename: opencaselaw-ch-decision-structure-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Decision Structure API
  slug: opencaselaw-ch-decision-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-decision-structure-api-openapi.yml
- filename: opencaselaw-ch-exports-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Exports API
  slug: opencaselaw-ch-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-exports-api-openapi.yml
- filename: opencaselaw-ch-legislation-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Legislation API
  slug: opencaselaw-ch-legislation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-legislation-api-openapi.yml
- filename: opencaselaw-ch-materialien-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Materialien API
  slug: opencaselaw-ch-materialien-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-materialien-api-openapi.yml
- filename: opencaselaw-ch-research-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Research API
  slug: opencaselaw-ch-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-research-api-openapi.yml
- filename: opencaselaw-ch-scholarship-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Scholarship API
  slug: opencaselaw-ch-scholarship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-scholarship-api-openapi.yml
- filename: opencaselaw-ch-statutes-api-openapi.yml
  format: yaml
  label: OpenCaseLaw Statutes API
  slug: opencaselaw-ch-statutes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opencaselaw-ch/openapi/opencaselaw-ch-statutes-api-openapi.yml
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
  domain: opencaselaw.ch
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 22:50:49 2027 GMT
  host: opencaselaw.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 08:05:24 2027 GMT
  host: mcp.opencaselaw.ch
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenCaseLaw Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenCaseLaw, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: OpenCaseLaw
provider_slug: opencaselaw-ch
slug: opencaselaw-ch-domain-security
source_filename: opencaselaw-ch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opencaselaw.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 22:50:49 2027 GMT\n  hsts: false\n- host: mcp.opencaselaw.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 08:05:24 2027 GMT\n  hsts: null\ndomains:\n- domain: opencaselaw.ch\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opencaselaw-ch/security/opencaselaw-ch-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Legal
- Open Data
- Switzerland
- Court Decisions
- Legislation
---
