---
api_specs:
- filename: xdogtrading-com-admin-api-openapi.yml
  format: yaml
  label: xDog Trading Admin API
  slug: xdogtrading-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-admin-api-openapi.yml
- filename: xdogtrading-com-health-api-openapi.yml
  format: yaml
  label: xDog Trading Health API
  slug: xdogtrading-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-health-api-openapi.yml
- filename: xdogtrading-com-healthz-api-openapi.yml
  format: yaml
  label: xDog Trading Healthz API
  slug: xdogtrading-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-healthz-api-openapi.yml
- filename: xdogtrading-com-mcp-api-openapi.yml
  format: yaml
  label: xDog Trading MCP API
  slug: xdogtrading-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-mcp-api-openapi.yml
- filename: xdogtrading-com-oauth-api-openapi.yml
  format: yaml
  label: xDog Trading OAuth API
  slug: xdogtrading-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-oauth-api-openapi.yml
- filename: xdogtrading-com-tools-api-openapi.yml
  format: yaml
  label: xDog Trading Tools API
  slug: xdogtrading-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdogtrading-com/openapi/xdogtrading-com-tools-api-openapi.yml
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
  domain: xdogtrading.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 00:55:12 2027 GMT
  host: xdogtrading.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 05:25:55 2027 GMT
  host: api.xdogtrading.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: xDog Trading Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xDog Trading, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: xDog Trading
provider_slug: xdogtrading-com
slug: xdogtrading-com-domain-security
source_filename: xdogtrading-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xdogtrading.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 00:55:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.xdogtrading.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 05:25:55 2027 GMT\n  hsts: null\ndomains:\n- domain: xdogtrading.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xdogtrading-com/security/xdogtrading-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Trading
- Market Data
- Real-Time
- Tools
---
