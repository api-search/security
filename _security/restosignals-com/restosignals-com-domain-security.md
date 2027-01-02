---
api_specs:
- filename: restosignals-com-account-api-openapi.yml
  format: yaml
  label: restosignals-com Account API
  slug: restosignals-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-account-api-openapi.yml
- filename: restosignals-com-auth-api-openapi.yml
  format: yaml
  label: restosignals-com Auth API
  slug: restosignals-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-auth-api-openapi.yml
- filename: restosignals-com-billing-api-openapi.yml
  format: yaml
  label: restosignals-com Billing API
  slug: restosignals-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-billing-api-openapi.yml
- filename: restosignals-com-config-api-openapi.yml
  format: yaml
  label: restosignals-com Config API
  slug: restosignals-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-config-api-openapi.yml
- filename: restosignals-com-export-api-openapi.yml
  format: yaml
  label: restosignals-com Export API
  slug: restosignals-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-export-api-openapi.yml
- filename: restosignals-com-health-api-openapi.yml
  format: yaml
  label: restosignals-com Health API
  slug: restosignals-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-health-api-openapi.yml
- filename: restosignals-com-keys-api-openapi.yml
  format: yaml
  label: restosignals-com Keys API
  slug: restosignals-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-keys-api-openapi.yml
- filename: restosignals-com-mcp-api-openapi.yml
  format: yaml
  label: restosignals-com MCP API
  slug: restosignals-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-mcp-api-openapi.yml
- filename: restosignals-com-me-api-openapi.yml
  format: yaml
  label: restosignals-com Me API
  slug: restosignals-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-me-api-openapi.yml
- filename: restosignals-com-openings-api-openapi.yml
  format: yaml
  label: restosignals-com Openings API
  slug: restosignals-com-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-openings-api-openapi.yml
- filename: restosignals-com-register-api-openapi.yml
  format: yaml
  label: restosignals-com Register API
  slug: restosignals-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-register-api-openapi.yml
- filename: restosignals-com-signals-api-openapi.yml
  format: yaml
  label: restosignals-com Signals API
  slug: restosignals-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-signals-api-openapi.yml
- filename: restosignals-com-usage-api-openapi.yml
  format: yaml
  label: restosignals-com Usage API
  slug: restosignals-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-usage-api-openapi.yml
- filename: restosignals-com-webhooks-api-openapi.yml
  format: yaml
  label: restosignals-com Webhooks API
  slug: restosignals-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restosignals-com/openapi/restosignals-com-webhooks-api-openapi.yml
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
  domain: restosignals.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 18:39:35 2027 GMT
  host: restosignals.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 20:47:36 2027 GMT
  host: api.restosignals.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: restosignals-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for restosignals-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: restosignals-com
provider_slug: restosignals-com
slug: restosignals-com-domain-security
source_filename: restosignals-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restosignals.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:39:35 2027 GMT\n  hsts: false\n- host: api.restosignals.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 20:47:36 2027 GMT\n  hsts: null\ndomains:\n- domain: restosignals.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restosignals-com/security/restosignals-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Restaurant
- Data
- MCP
- Lead Generation
---
