---
api_specs:
- filename: ofx-authorization-code-api-openapi.yml
  format: yaml
  label: OFX Authorization Code API
  slug: ofx-authorization-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-authorization-code-api-openapi.yml
- filename: ofx-authorize-api-openapi.yml
  format: yaml
  label: OFX Authorize API
  slug: ofx-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-authorize-api-openapi.yml
- filename: ofx-business-api-openapi.yml
  format: yaml
  label: OFX Business API
  slug: ofx-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-business-api-openapi.yml
- filename: ofx-oauth-api-openapi.yml
  format: yaml
  label: OFX OAuth API
  slug: ofx-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-oauth-api-openapi.yml
- filename: ofx-ofxrates-api-openapi.yml
  format: yaml
  label: OFX Ofxrates API
  slug: ofx-ofxrates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-ofxrates-api-openapi.yml
- filename: ofx-open-banking-api-openapi.yml
  format: yaml
  label: OFX Open Banking API
  slug: ofx-open-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-open-banking-api-openapi.yml
- filename: ofx-refresh-token-api-openapi.yml
  format: yaml
  label: OFX Refresh Token API
  slug: ofx-refresh-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-refresh-token-api-openapi.yml
- filename: ofx-token-api-openapi.yml
  format: yaml
  label: OFX Token API
  slug: ofx-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ofx/openapi/ofx-token-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ofx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: www.ofx.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 13:06:26 2027 GMT
  host: api-docs.ofx.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 15 23:59:59 2027 GMT
  host: beta.api.ofx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OFX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OFX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OFX
provider_slug: ofx
slug: ofx-domain-security
source_filename: ofx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ofx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api-docs.ofx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 13:06:26 2027 GMT\n  hsts: null\n- host: beta.api.ofx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ofx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n\
  \  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ofx/security/ofx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Money Transfer
- Fintech
- Banking
---
