---
api_specs:
- filename: origami-risk-authentication-api-openapi.yml
  format: yaml
  label: Origami Risk Authentication API
  slug: origami-risk-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-authentication-api-openapi.yml
- filename: origami-risk-hastokenexpired-api-openapi.yml
  format: yaml
  label: Origami Risk Has Token Expired API
  slug: origami-risk-hastokenexpired-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-hastokenexpired-api-openapi.yml
- filename: origami-risk-new-endpoint-1-api-openapi.yml
  format: yaml
  label: Origami Risk New Endpoint 1 API
  slug: origami-risk-new-endpoint-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-new-endpoint-1-api-openapi.yml
- filename: origami-risk-new-endpoint-api-openapi.yml
  format: yaml
  label: Origami Risk New Endpoint API
  slug: origami-risk-new-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-new-endpoint-api-openapi.yml
- filename: origami-risk-requests-api-openapi.yml
  format: yaml
  label: Origami Risk Requests API
  slug: origami-risk-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami-risk/openapi/origami-risk-requests-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: origamirisk.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dais.com
  mta_sts: false
  mx: 11
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  2 10:35:33 2027 GMT
  host: www.origamirisk.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 22:28:17 2027 GMT
  host: developers.origamirisk.com
  hsts: true
  hsts_max_age: 31536000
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
- host: origamirater-standard.dev.dais.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Origami Risk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Origami Risk, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Origami Risk
provider_slug: origami-risk
slug: origami-risk-domain-security
source_filename: origami-risk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.origamirisk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 10:35:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developers.origamirisk.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 22:28:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: origamirater-standard.dev.dais.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: origamirisk.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dais.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 11\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/origami-risk/security/origami-risk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Insurance
- United States
- Property and Casualty
- Policy Administration
- Claims
- Underwriting
- Core Systems
- Risk Management
- Workers Compensation
- Insurtech
- Billing
---
