---
api_specs:
- filename: onegrep-account-api-openapi.yml
  format: yaml
  label: OneGrep Account API
  slug: onegrep-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-account-api-openapi.yml
- filename: onegrep-ai-txt-api-openapi.yml
  format: yaml
  label: OneGrep Ai.txt API
  slug: onegrep-ai-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-ai-txt-api-openapi.yml
- filename: onegrep-audit-api-openapi.yml
  format: yaml
  label: OneGrep Audit API
  slug: onegrep-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-audit-api-openapi.yml
- filename: onegrep-flags-api-openapi.yml
  format: yaml
  label: OneGrep Flags API
  slug: onegrep-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-flags-api-openapi.yml
- filename: onegrep-health-api-openapi.yml
  format: yaml
  label: OneGrep Health API
  slug: onegrep-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-health-api-openapi.yml
- filename: onegrep-integrations-api-openapi.yml
  format: yaml
  label: OneGrep Integrations API
  slug: onegrep-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-integrations-api-openapi.yml
- filename: onegrep-policies-api-openapi.yml
  format: yaml
  label: OneGrep Policies API
  slug: onegrep-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-policies-api-openapi.yml
- filename: onegrep-providers-api-openapi.yml
  format: yaml
  label: OneGrep Providers API
  slug: onegrep-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-providers-api-openapi.yml
- filename: onegrep-sdk-api-openapi.yml
  format: yaml
  label: OneGrep SDK API
  slug: onegrep-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-sdk-api-openapi.yml
- filename: onegrep-search-api-openapi.yml
  format: yaml
  label: OneGrep Search API
  slug: onegrep-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-search-api-openapi.yml
- filename: onegrep-secrets-api-openapi.yml
  format: yaml
  label: OneGrep Secrets API
  slug: onegrep-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-secrets-api-openapi.yml
- filename: onegrep-servers-api-openapi.yml
  format: yaml
  label: OneGrep Servers API
  slug: onegrep-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-servers-api-openapi.yml
- filename: onegrep-strategy-api-openapi.yml
  format: yaml
  label: OneGrep Strategy API
  slug: onegrep-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-strategy-api-openapi.yml
- filename: onegrep-toolprints-api-openapi.yml
  format: yaml
  label: OneGrep Toolprints API
  slug: onegrep-toolprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-toolprints-api-openapi.yml
- filename: onegrep-tools-api-openapi.yml
  format: yaml
  label: OneGrep Tools API
  slug: onegrep-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onegrep/openapi/onegrep-tools-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: onegrep.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.onegrep.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1082)'
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OneGrep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OneGrep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS; 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: OneGrep
provider_slug: onegrep
slug: onegrep-domain-security
source_filename: onegrep-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onegrep.dev\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has\n    expired (_ssl.c:1082)'\n  hsts: null\ndomains:\n- domain: onegrep.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onegrep/security/onegrep-domain-security.yml
summary_line: DNSSEC
tags:
- Company
- AI Agents
- MCP
- Tool Selection
- Developer Tools
- DevOps
- SDK
- Semantic Search
---
