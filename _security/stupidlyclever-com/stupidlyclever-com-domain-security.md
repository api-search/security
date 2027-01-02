---
api_specs:
- filename: stupidlyclever-com-business-finance-api-openapi.yml
  format: yaml
  label: Stupidly Clever Business Finance API
  slug: stupidlyclever-com-business-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-business-finance-api-openapi.yml
- filename: stupidlyclever-com-composite-api-openapi.yml
  format: yaml
  label: Stupidly Clever Composite API
  slug: stupidlyclever-com-composite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-composite-api-openapi.yml
- filename: stupidlyclever-com-dates-time-api-openapi.yml
  format: yaml
  label: Stupidly Clever Dates & Time API
  slug: stupidlyclever-com-dates-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-dates-time-api-openapi.yml
- filename: stupidlyclever-com-developer-tools-api-openapi.yml
  format: yaml
  label: Stupidly Clever Developer Tools API
  slug: stupidlyclever-com-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-developer-tools-api-openapi.yml
- filename: stupidlyclever-com-energy-api-openapi.yml
  format: yaml
  label: Stupidly Clever Energy API
  slug: stupidlyclever-com-energy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-energy-api-openapi.yml
- filename: stupidlyclever-com-finance-api-openapi.yml
  format: yaml
  label: Stupidly Clever Finance API
  slug: stupidlyclever-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-finance-api-openapi.yml
- filename: stupidlyclever-com-global-api-openapi.yml
  format: yaml
  label: Stupidly Clever Global API
  slug: stupidlyclever-com-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-global-api-openapi.yml
- filename: stupidlyclever-com-health-api-openapi.yml
  format: yaml
  label: Stupidly Clever Health API
  slug: stupidlyclever-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-health-api-openapi.yml
- filename: stupidlyclever-com-health-life-api-openapi.yml
  format: yaml
  label: Stupidly Clever Health & Life API
  slug: stupidlyclever-com-health-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-health-life-api-openapi.yml
- filename: stupidlyclever-com-income-wealth-api-openapi.yml
  format: yaml
  label: Stupidly Clever Income & Wealth API
  slug: stupidlyclever-com-income-wealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-income-wealth-api-openapi.yml
- filename: stupidlyclever-com-project-management-api-openapi.yml
  format: yaml
  label: Stupidly Clever Project Management API
  slug: stupidlyclever-com-project-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-project-management-api-openapi.yml
- filename: stupidlyclever-com-science-stats-api-openapi.yml
  format: yaml
  label: Stupidly Clever Science & Stats API
  slug: stupidlyclever-com-science-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-science-stats-api-openapi.yml
- filename: stupidlyclever-com-status-api-openapi.yml
  format: yaml
  label: Stupidly Clever Status API
  slug: stupidlyclever-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stupidlyclever-com/openapi/stupidlyclever-com-status-api-openapi.yml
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
  domain: stupidlyclever.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 20:31:48 2027 GMT
  host: stupidlyclever.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 01:16:18 2027 GMT
  host: www.stupidlyclever.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 09:30:23 2027 GMT
  host: api.stupidlyclever.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stupidly Clever Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stupidly Clever, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stupidly Clever
provider_slug: stupidlyclever-com
slug: stupidlyclever-com-domain-security
source_filename: stupidlyclever-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stupidlyclever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:31:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.stupidlyclever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 01:16:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.stupidlyclever.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 09:30:23 2027 GMT\n  hsts: null\ndomains:\n- domain: stupidlyclever.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stupidlyclever-com/security/stupidlyclever-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Calculators
- Finance
- Health
- Demographics
---
