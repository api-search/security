---
api_specs:
- filename: tradedashboard-eu-api-key-api-openapi.yml
  format: yaml
  label: EU Trade Explorer API Key API
  slug: tradedashboard-eu-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-api-key-api-openapi.yml
- filename: tradedashboard-eu-auth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Auth API
  slug: tradedashboard-eu-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-auth-api-openapi.yml
- filename: tradedashboard-eu-autonomy-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Autonomy API
  slug: tradedashboard-eu-autonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-autonomy-api-openapi.yml
- filename: tradedashboard-eu-concentration-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Concentration API
  slug: tradedashboard-eu-concentration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-concentration-api-openapi.yml
- filename: tradedashboard-eu-dashboard-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Dashboard API
  slug: tradedashboard-eu-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-dashboard-api-openapi.yml
- filename: tradedashboard-eu-oauth-api-openapi.yml
  format: yaml
  label: EU Trade Explorer OAuth API
  slug: tradedashboard-eu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-oauth-api-openapi.yml
- filename: tradedashboard-eu-production-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Production API
  slug: tradedashboard-eu-production-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-production-api-openapi.yml
- filename: tradedashboard-eu-reference-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reference API
  slug: tradedashboard-eu-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reference-api-openapi.yml
- filename: tradedashboard-eu-reports-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Reports API
  slug: tradedashboard-eu-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-reports-api-openapi.yml
- filename: tradedashboard-eu-searches-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Searches API
  slug: tradedashboard-eu-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-searches-api-openapi.yml
- filename: tradedashboard-eu-subcodes-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Subcodes API
  slug: tradedashboard-eu-subcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-subcodes-api-openapi.yml
- filename: tradedashboard-eu-theme-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Theme API
  slug: tradedashboard-eu-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-theme-api-openapi.yml
- filename: tradedashboard-eu-volatility-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Volatility API
  slug: tradedashboard-eu-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-volatility-api-openapi.yml
- filename: tradedashboard-eu-vulnerability-api-openapi.yml
  format: yaml
  label: EU Trade Explorer Vulnerability API
  slug: tradedashboard-eu-vulnerability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradedashboard-eu/openapi/tradedashboard-eu-vulnerability-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tradedashboard.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 05:41:00 2027 GMT
  host: tradedashboard.eu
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
name: EU Trade Explorer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EU Trade Explorer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EU Trade Explorer
provider_slug: tradedashboard-eu
slug: tradedashboard-eu-domain-security
source_filename: tradedashboard-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradedashboard.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradedashboard.eu\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradedashboard-eu/security/tradedashboard-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Trade
- Data
- Eurostat
- Analytics
---
