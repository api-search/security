---
api_specs:
- filename: didlogic-com-account-balance-api-openapi.yml
  format: yaml
  label: DID Logic Account Balance API
  slug: didlogic-com-account-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-account-balance-api-openapi.yml
- filename: didlogic-com-api-access-api-openapi.yml
  format: yaml
  label: DID Logic API Access API
  slug: didlogic-com-api-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-api-access-api-openapi.yml
- filename: didlogic-com-calls-api-openapi.yml
  format: yaml
  label: DID Logic Calls API
  slug: didlogic-com-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-calls-api-openapi.yml
- filename: didlogic-com-click2call-api-openapi.yml
  format: yaml
  label: DID Logic Click2 Call API
  slug: didlogic-com-click2call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-click2call-api-openapi.yml
- filename: didlogic-com-hlr-lookups-api-openapi.yml
  format: yaml
  label: DID Logic HLR Lookups API
  slug: didlogic-com-hlr-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-hlr-lookups-api-openapi.yml
- filename: didlogic-com-identities-api-openapi.yml
  format: yaml
  label: DID Logic Identities API
  slug: didlogic-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-identities-api-openapi.yml
- filename: didlogic-com-inbound-destinations-api-openapi.yml
  format: yaml
  label: DID Logic Inbound Destinations API
  slug: didlogic-com-inbound-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-inbound-destinations-api-openapi.yml
- filename: didlogic-com-kyc-documents-api-openapi.yml
  format: yaml
  label: DID Logic KYC Documents API
  slug: didlogic-com-kyc-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-kyc-documents-api-openapi.yml
- filename: didlogic-com-numbers-inventory-api-openapi.yml
  format: yaml
  label: DID Logic Numbers & Inventory API
  slug: didlogic-com-numbers-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-numbers-inventory-api-openapi.yml
- filename: didlogic-com-purchases-api-openapi.yml
  format: yaml
  label: DID Logic Purchases API
  slug: didlogic-com-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-purchases-api-openapi.yml
- filename: didlogic-com-reports-api-openapi.yml
  format: yaml
  label: DID Logic Reports API
  slug: didlogic-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-reports-api-openapi.yml
- filename: didlogic-com-risk-checks-api-openapi.yml
  format: yaml
  label: DID Logic Risk Checks API
  slug: didlogic-com-risk-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-risk-checks-api-openapi.yml
- filename: didlogic-com-sip-accounts-api-openapi.yml
  format: yaml
  label: DID Logic SIP Accounts API
  slug: didlogic-com-sip-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-sip-accounts-api-openapi.yml
- filename: didlogic-com-sms-api-openapi.yml
  format: yaml
  label: DID Logic SMS API
  slug: didlogic-com-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/didlogic-com/openapi/didlogic-com-sms-api-openapi.yml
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
  domain: didlogic.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 25 10:07:11 2027 GMT
  host: didlogic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 10:07:11 2027 GMT
  host: docs.didlogic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 10:07:11 2027 GMT
  host: app.didlogic.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DID Logic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DID Logic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DID Logic
provider_slug: didlogic-com
slug: didlogic-com-domain-security
source_filename: didlogic-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: didlogic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.didlogic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.didlogic.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 10:07:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: didlogic.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/didlogic-com/security/didlogic-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Telecommunications
- VoIP
- SIP Trunking
- DID Numbers
- SMS
- Voice
- MCP
---
