---
api_specs:
- filename: apono-api-reference-api-openapi.yml
  format: yaml
  label: Apono Api Reference API
  slug: apono-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apono/openapi/apono-api-reference-api-openapi.yml
- filename: apono-apono-api-api-openapi.yml
  format: yaml
  label: Apono Apono API
  slug: apono-apono-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apono/openapi/apono-apono-api-api-openapi.yml
- filename: apono-docs-api-openapi.yml
  format: yaml
  label: Apono Docs API
  slug: apono-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apono/openapi/apono-docs-api-openapi.yml
- filename: apono-user-api-openapi.yml
  format: yaml
  label: Apono User API
  slug: apono-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apono/openapi/apono-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: apono.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Feb 21 13:40:17 2027 GMT
  host: www.apono.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:54:12 2027 GMT
  host: docs.apono.io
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
- cert_expires: May 29 07:47:20 2027 GMT
  host: api.apono.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apono Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apono, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Apono
provider_slug: apono
slug: apono-domain-security
source_filename: apono-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apono.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 13:40:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.apono.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:54:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.apono.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 07:47:20 2027 GMT\n  hsts: null\ndomains:\n- domain: apono.io\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apono/security/apono-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Privileged Access Management
- Cloud Security
- Zero Standing Privilege
- AI Agents
- Identity Governance
---
