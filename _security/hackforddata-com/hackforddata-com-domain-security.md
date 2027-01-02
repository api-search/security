---
api_specs:
- filename: hackforddata-com-complaints-api-openapi.yml
  format: yaml
  label: Hackford Complaints API
  slug: hackforddata-com-complaints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-complaints-api-openapi.yml
- filename: hackforddata-com-enforcement-api-openapi.yml
  format: yaml
  label: Hackford Enforcement API
  slug: hackforddata-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-enforcement-api-openapi.yml
- filename: hackforddata-com-exports-api-openapi.yml
  format: yaml
  label: Hackford Exports API
  slug: hackforddata-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-exports-api-openapi.yml
- filename: hackforddata-com-firm-types-api-openapi.yml
  format: yaml
  label: Hackford Firm types API
  slug: hackforddata-com-firm-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-firm-types-api-openapi.yml
- filename: hackforddata-com-firms-api-openapi.yml
  format: yaml
  label: Hackford Firms API
  slug: hackforddata-com-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-firms-api-openapi.yml
- filename: hackforddata-com-people-api-openapi.yml
  format: yaml
  label: Hackford People API
  slug: hackforddata-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-people-api-openapi.yml
- filename: hackforddata-com-public-api-api-openapi.yml
  format: yaml
  label: Hackford Public API
  slug: hackforddata-com-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-public-api-api-openapi.yml
- filename: hackforddata-com-relationships-api-openapi.yml
  format: yaml
  label: Hackford Relationships API
  slug: hackforddata-com-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-relationships-api-openapi.yml
- filename: hackforddata-com-saved-searches-api-openapi.yml
  format: yaml
  label: Hackford Saved searches API
  slug: hackforddata-com-saved-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-saved-searches-api-openapi.yml
- filename: hackforddata-com-watchlists-api-openapi.yml
  format: yaml
  label: Hackford Watchlists API
  slug: hackforddata-com-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hackforddata-com/openapi/hackforddata-com-watchlists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hackforddata.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
hosts:
- cert_expires: Mar  9 05:34:55 2027 GMT
  host: hackforddata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 05:02:39 2027 GMT
  host: docs.hackforddata.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 18:55:34 2027 GMT
  host: api.hackforddata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hackford Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hackford, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Hackford
provider_slug: hackforddata-com
slug: hackforddata-com-domain-security
source_filename: hackforddata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hackforddata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:34:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.hackforddata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:02:39 2027 GMT\n  hsts: false\n- host: api.hackforddata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 18:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hackforddata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hackforddata-com/security/hackforddata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Intelligence
- Financial Services
- Regulatory
- B2B
- Compliance
---
