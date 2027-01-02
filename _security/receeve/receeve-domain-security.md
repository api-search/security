---
api_specs:
- filename: receeve-account-api-openapi.yml
  format: yaml
  label: Receeve Account API
  slug: receeve-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-account-api-openapi.yml
- filename: receeve-accountmandate-api-openapi.yml
  format: yaml
  label: Receeve AccountMandate API
  slug: receeve-accountmandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-accountmandate-api-openapi.yml
- filename: receeve-claim-api-openapi.yml
  format: yaml
  label: Receeve Claim API
  slug: receeve-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-claim-api-openapi.yml
- filename: receeve-customtriggers-api-openapi.yml
  format: yaml
  label: Receeve CustomTriggers API
  slug: receeve-customtriggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-customtriggers-api-openapi.yml
- filename: receeve-debtor-api-openapi.yml
  format: yaml
  label: Receeve Debtor API
  slug: receeve-debtor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-debtor-api-openapi.yml
- filename: receeve-event-api-openapi.yml
  format: yaml
  label: Receeve Event API
  slug: receeve-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-event-api-openapi.yml
- filename: receeve-files-api-openapi.yml
  format: yaml
  label: Receeve Files API
  slug: receeve-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-files-api-openapi.yml
- filename: receeve-finance-instalments-v2-api-openapi.yml
  format: yaml
  label: Receeve Finance Instalments V2 API
  slug: receeve-finance-instalments-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-finance-instalments-v2-api-openapi.yml
- filename: receeve-finance-settlements-api-openapi.yml
  format: yaml
  label: Receeve Finance Settlements API
  slug: receeve-finance-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-finance-settlements-api-openapi.yml
- filename: receeve-journey-api-openapi.yml
  format: yaml
  label: Receeve Journey API
  slug: receeve-journey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-journey-api-openapi.yml
- filename: receeve-message-api-openapi.yml
  format: yaml
  label: Receeve Message API
  slug: receeve-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-message-api-openapi.yml
- filename: receeve-promisetopay-api-openapi.yml
  format: yaml
  label: Receeve PromiseToPay API
  slug: receeve-promisetopay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-promisetopay-api-openapi.yml
- filename: receeve-security-api-openapi.yml
  format: yaml
  label: Receeve Security API
  slug: receeve-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-security-api-openapi.yml
- filename: receeve-landing-page-api-openapi.yml
  format: yaml
  label: Receeve Landing Page API
  slug: receeve-landing-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receeve/openapi/receeve-landing-page-api-openapi.yml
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
  domain: receeve.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: receive-demo.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr  1 23:59:59 2027 GMT
  host: receeve.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: api.receeve.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.receive-demo.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Receeve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Receeve, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Receeve
provider_slug: receeve
slug: receeve-domain-security
source_filename: receeve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: receeve.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.receeve.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: false\n- host: api.receive-demo.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: receeve.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: receive-demo.com\n\
  \  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/receeve/security/receeve-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Debt Collection
- Receivables Management
- Debt Servicing
- Collection
- Fintech
- Payments
- Webhook
- Financial Services
- Dunning
---
