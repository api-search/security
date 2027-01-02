---
api_specs:
- filename: slimlytics-com-account-api-openapi.yml
  format: yaml
  label: Slimlytics Account API
  slug: slimlytics-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-account-api-openapi.yml
- filename: slimlytics-com-admin-api-openapi.yml
  format: yaml
  label: Slimlytics Admin API
  slug: slimlytics-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-admin-api-openapi.yml
- filename: slimlytics-com-api-tokens-api-openapi.yml
  format: yaml
  label: Slimlytics API tokens API
  slug: slimlytics-com-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-api-tokens-api-openapi.yml
- filename: slimlytics-com-authentication-api-openapi.yml
  format: yaml
  label: Slimlytics Authentication API
  slug: slimlytics-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-authentication-api-openapi.yml
- filename: slimlytics-com-billing-api-openapi.yml
  format: yaml
  label: Slimlytics Billing API
  slug: slimlytics-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-billing-api-openapi.yml
- filename: slimlytics-com-collection-api-openapi.yml
  format: yaml
  label: Slimlytics Collection API
  slug: slimlytics-com-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-collection-api-openapi.yml
- filename: slimlytics-com-goals-api-openapi.yml
  format: yaml
  label: Slimlytics Goals API
  slug: slimlytics-com-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-goals-api-openapi.yml
- filename: slimlytics-com-mcp-oauth-api-openapi.yml
  format: yaml
  label: Slimlytics MCP OAuth API
  slug: slimlytics-com-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-mcp-oauth-api-openapi.yml
- filename: slimlytics-com-real-time-api-openapi.yml
  format: yaml
  label: Slimlytics Real time API
  slug: slimlytics-com-real-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-real-time-api-openapi.yml
- filename: slimlytics-com-reporting-api-openapi.yml
  format: yaml
  label: Slimlytics Reporting API
  slug: slimlytics-com-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-reporting-api-openapi.yml
- filename: slimlytics-com-sites-api-openapi.yml
  format: yaml
  label: Slimlytics Sites API
  slug: slimlytics-com-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-sites-api-openapi.yml
- filename: slimlytics-com-system-api-openapi.yml
  format: yaml
  label: Slimlytics System API
  slug: slimlytics-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-system-api-openapi.yml
- filename: slimlytics-com-tracking-setup-api-openapi.yml
  format: yaml
  label: Slimlytics Tracking setup API
  slug: slimlytics-com-tracking-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slimlytics-com/openapi/slimlytics-com-tracking-setup-api-openapi.yml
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
  domain: slimlytics.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 05:59:53 2027 GMT
  host: slimlytics.com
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
name: Slimlytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Slimlytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Slimlytics
provider_slug: slimlytics-com
slug: slimlytics-com-domain-security
source_filename: slimlytics-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slimlytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:59:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: slimlytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slimlytics-com/security/slimlytics-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Analytics
- Privacy
- Real-Time
- Open Source
- AI Integration
---
