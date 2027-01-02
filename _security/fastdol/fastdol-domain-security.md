---
api_specs:
- filename: fastdol-auth-api-openapi.yml
  format: yaml
  label: FastDOL Auth API
  slug: fastdol-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-auth-api-openapi.yml
- filename: fastdol-dashboard-api-openapi.yml
  format: yaml
  label: FastDOL Dashboard API
  slug: fastdol-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-dashboard-api-openapi.yml
- filename: fastdol-employers-api-openapi.yml
  format: yaml
  label: FastDOL Employers API
  slug: fastdol-employers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-employers-api-openapi.yml
- filename: fastdol-export-api-openapi.yml
  format: yaml
  label: FastDOL Export API
  slug: fastdol-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-export-api-openapi.yml
- filename: fastdol-health-api-openapi.yml
  format: yaml
  label: FastDOL Health API
  slug: fastdol-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-health-api-openapi.yml
- filename: fastdol-industries-api-openapi.yml
  format: yaml
  label: FastDOL Industries API
  slug: fastdol-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-industries-api-openapi.yml
- filename: fastdol-inspections-api-openapi.yml
  format: yaml
  label: FastDOL Inspections API
  slug: fastdol-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-inspections-api-openapi.yml
- filename: fastdol-sitemap-api-openapi.yml
  format: yaml
  label: FastDOL Sitemap API
  slug: fastdol-sitemap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-sitemap-api-openapi.yml
- filename: fastdol-stats-api-openapi.yml
  format: yaml
  label: FastDOL Stats API
  slug: fastdol-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-stats-api-openapi.yml
- filename: fastdol-usage-api-openapi.yml
  format: yaml
  label: FastDOL Usage API
  slug: fastdol-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-usage-api-openapi.yml
- filename: fastdol-webhooks-api-openapi.yml
  format: yaml
  label: FastDOL Webhooks API
  slug: fastdol-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastdol/openapi/fastdol-webhooks-api-openapi.yml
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
  domain: fastdol.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 08:03:30 2027 GMT
  host: fastdol.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.fastdol.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FastDOL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastDOL, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FastDOL
provider_slug: fastdol
slug: fastdol-domain-security
source_filename: fastdol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastdol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:03:30 2027 GMT\n  hsts: null\n- host: api.fastdol.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fastdol.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastdol/security/fastdol-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- OSHA
- Compliance
- Workplace Safety
- Public Records
- Federal Enforcement
- Labor
---
