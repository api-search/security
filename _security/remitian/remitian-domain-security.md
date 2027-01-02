---
api_specs:
- filename: remitian-accounts-api-openapi.yml
  format: yaml
  label: Remitian Accounts API
  slug: remitian-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitian/openapi/remitian-accounts-api-openapi.yml
- filename: remitian-audit-logs-api-openapi.yml
  format: yaml
  label: Remitian Audit Logs API
  slug: remitian-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitian/openapi/remitian-audit-logs-api-openapi.yml
- filename: remitian-jurisdictions-api-openapi.yml
  format: yaml
  label: Remitian Jurisdictions API
  slug: remitian-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitian/openapi/remitian-jurisdictions-api-openapi.yml
- filename: remitian-payments-api-openapi.yml
  format: yaml
  label: Remitian Payments API
  slug: remitian-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitian/openapi/remitian-payments-api-openapi.yml
- filename: remitian-webhooks-api-openapi.yml
  format: yaml
  label: Remitian Webhooks API
  slug: remitian-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remitian/openapi/remitian-webhooks-api-openapi.yml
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
  domain: remitian.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 21:51:19 2027 GMT
  host: remitian.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 23:59:59 2027 GMT
  host: api.remitian.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Remitian Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remitian, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Remitian
provider_slug: remitian
slug: remitian-domain-security
source_filename: remitian-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remitian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:51:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.remitian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: remitian.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remitian/security/remitian-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tax
- Payments
- Fintech
- Accounting
- Webhook
- Embedded Payments
---
