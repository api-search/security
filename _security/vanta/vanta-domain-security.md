---
api_specs:
- filename: vanta-auditors-api-openapi.yml
  format: yaml
  label: Vanta Auditors API
  slug: vanta-auditors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-auditors-api-openapi.yml
- filename: vanta-audits-api-openapi.yml
  format: yaml
  label: Vanta Audits API
  slug: vanta-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-audits-api-openapi.yml
- filename: vanta-authentication-api-openapi.yml
  format: yaml
  label: Vanta Authentication API
  slug: vanta-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-authentication-api-openapi.yml
- filename: vanta-controls-api-openapi.yml
  format: yaml
  label: Vanta Controls API
  slug: vanta-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-controls-api-openapi.yml
- filename: vanta-documents-api-openapi.yml
  format: yaml
  label: Vanta Documents API
  slug: vanta-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-documents-api-openapi.yml
- filename: vanta-integrations-api-openapi.yml
  format: yaml
  label: Vanta Integrations API
  slug: vanta-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-integrations-api-openapi.yml
- filename: vanta-resources-api-openapi.yml
  format: yaml
  label: Vanta Resources API
  slug: vanta-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-resources-api-openapi.yml
- filename: vanta-tests-api-openapi.yml
  format: yaml
  label: Vanta Tests API
  slug: vanta-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-tests-api-openapi.yml
- filename: vanta-users-api-openapi.yml
  format: yaml
  label: Vanta Users API
  slug: vanta-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-users-api-openapi.yml
- filename: vanta-vendors-api-openapi.yml
  format: yaml
  label: Vanta Vendors API
  slug: vanta-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-vendors-api-openapi.yml
- filename: vanta-vulnerabilities-api-openapi.yml
  format: yaml
  label: Vanta Vulnerabilities API
  slug: vanta-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vanta/openapi/vanta-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vanta.com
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
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Jan 26 19:24:03 2027 GMT
  host: www.vanta.com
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
- cert_expires: Feb 15 20:09:38 2027 GMT
  host: developer.vanta.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 10:22:42 2027 GMT
  host: api.vanta.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vanta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vanta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vanta
provider_slug: vanta
slug: vanta-domain-security
source_filename: vanta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vanta.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 19:24:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.vanta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:09:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vanta.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 10:22:42 2027 GMT\n  hsts: null\ndomains:\n- domain: vanta.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - zoom\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vanta/security/vanta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cybersecurity
- Compliance
- Security
- Governance
- Risk Management
---
