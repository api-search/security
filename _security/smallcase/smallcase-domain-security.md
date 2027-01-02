---
api_specs:
- filename: smallcase-backend-api-openapi.yml
  format: yaml
  label: Smallcase Backend API
  slug: smallcase-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-backend-api-openapi.yml
- filename: smallcase-engine-api-openapi.yml
  format: yaml
  label: Smallcase Engine API
  slug: smallcase-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-engine-api-openapi.yml
- filename: smallcase-gateway-api-openapi.yml
  format: yaml
  label: Smallcase Gateway API
  slug: smallcase-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-gateway-api-openapi.yml
- filename: smallcase-transaction-api-openapi.yml
  format: yaml
  label: Smallcase Transaction API
  slug: smallcase-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smallcase/openapi/smallcase-transaction-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smallcase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: www.smallcase.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Smallcase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smallcase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Smallcase
provider_slug: smallcase
slug: smallcase-domain-security
source_filename: smallcase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smallcase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: smallcase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smallcase/security/smallcase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Investment
- Model Portfolios
- Stocks
- ETFs
- Mutual Funds
- Fixed Deposits
- Financial App
---
