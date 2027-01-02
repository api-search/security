---
api_specs:
- filename: textforagents-com-accounts-api-openapi.yml
  format: yaml
  label: textforagents-com Accounts API
  slug: textforagents-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-accounts-api-openapi.yml
- filename: textforagents-com-admin-api-openapi.yml
  format: yaml
  label: textforagents-com Admin API
  slug: textforagents-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-admin-api-openapi.yml
- filename: textforagents-com-auth-api-openapi.yml
  format: yaml
  label: textforagents-com Auth API
  slug: textforagents-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-auth-api-openapi.yml
- filename: textforagents-com-billing-api-openapi.yml
  format: yaml
  label: textforagents-com Billing API
  slug: textforagents-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-billing-api-openapi.yml
- filename: textforagents-com-health-api-openapi.yml
  format: yaml
  label: textforagents-com Health API
  slug: textforagents-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-health-api-openapi.yml
- filename: textforagents-com-legal-api-openapi.yml
  format: yaml
  label: textforagents-com Legal API
  slug: textforagents-com-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-legal-api-openapi.yml
- filename: textforagents-com-messages-api-openapi.yml
  format: yaml
  label: textforagents-com Messages API
  slug: textforagents-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-messages-api-openapi.yml
- filename: textforagents-com-support-api-openapi.yml
  format: yaml
  label: textforagents-com Support API
  slug: textforagents-com-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-support-api-openapi.yml
- filename: textforagents-com-wallet-creation-api-openapi.yml
  format: yaml
  label: textforagents-com Wallet Creation API
  slug: textforagents-com-wallet-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-wallet-creation-api-openapi.yml
- filename: textforagents-com-webhooks-api-openapi.yml
  format: yaml
  label: textforagents-com Webhooks API
  slug: textforagents-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-webhooks-api-openapi.yml
- filename: textforagents-com-x402-api-openapi.yml
  format: yaml
  label: textforagents-com X402 API
  slug: textforagents-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/textforagents-com/openapi/textforagents-com-x402-api-openapi.yml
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
  domain: textforagents.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 17:58:17 2027 GMT
  host: textforagents.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 17:58:17 2027 GMT
  host: api.textforagents.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TextForAgents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TextForAgents, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TextForAgents
provider_slug: textforagents-com
slug: textforagents-com-domain-security
source_filename: textforagents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: textforagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:58:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.textforagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 17:58:17 2027 GMT\n  hsts: null\ndomains:\n- domain: textforagents.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/textforagents-com/security/textforagents-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Telephony
- SMS
- Agents
---
