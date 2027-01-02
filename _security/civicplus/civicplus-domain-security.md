---
api_specs:
- filename: civicplus-request-api-openapi.yml
  format: yaml
  label: CivicPlus Request API
  slug: civicplus-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civicplus/openapi/civicplus-request-api-openapi.yml
- filename: civicplus-requests-response-format-api-openapi.yml
  format: yaml
  label: CivicPlus Requests.{response Format} API
  slug: civicplus-requests-response-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civicplus/openapi/civicplus-requests-response-format-api-openapi.yml
- filename: civicplus-services-api-openapi.yml
  format: yaml
  label: CivicPlus Services API
  slug: civicplus-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civicplus/openapi/civicplus-services-api-openapi.yml
- filename: civicplus-services-response-format-api-openapi.yml
  format: yaml
  label: CivicPlus Services.{response Format} API
  slug: civicplus-services-response-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civicplus/openapi/civicplus-services-response-format-api-openapi.yml
- filename: civicplus-tokens-api-openapi.yml
  format: yaml
  label: CivicPlus Tokens API
  slug: civicplus-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civicplus/openapi/civicplus-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: civicplus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: seeclickfix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 22:24:11 2027 GMT
  host: www.civicplus.com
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
- cert_expires: Jan 31 05:22:11 2027 GMT
  host: dev.seeclickfix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 05:22:11 2027 GMT
  host: seeclickfix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CivicPlus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CivicPlus, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CivicPlus
provider_slug: civicplus
slug: civicplus-domain-security
source_filename: civicplus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.civicplus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:24:11 2027 GMT\n  hsts: null\n- host: dev.seeclickfix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 05:22:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: seeclickfix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 05:22:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: civicplus.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: seeclickfix.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/civicplus/security/civicplus-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Government
- GovTech
- Local Government
- '311'
- Civic Engagement
- Public Records
- Service Requests
---
