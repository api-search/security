---
api_specs:
- filename: aserto-authorizer-api-openapi.yml
  format: yaml
  label: Aserto Authorizer API
  slug: aserto-authorizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-authorizer-api-openapi.yml
- filename: aserto-decision-logs-api-openapi.yml
  format: yaml
  label: Aserto Decision Logs API
  slug: aserto-decision-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-decision-logs-api-openapi.yml
- filename: aserto-directory-api-openapi.yml
  format: yaml
  label: Aserto Directory API
  slug: aserto-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-directory-api-openapi.yml
- filename: aserto-info-api-openapi.yml
  format: yaml
  label: Aserto Info API
  slug: aserto-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-info-api-openapi.yml
- filename: aserto-policy-api-openapi.yml
  format: yaml
  label: Aserto Policy API
  slug: aserto-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-policy-api-openapi.yml
- filename: aserto-auth-zen-api-openapi.yml
  format: yaml
  label: Aserto Auth ZEN API
  slug: aserto-auth-zen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aserto/openapi/aserto-auth-zen-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: aserto.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 30 04:13:48 2027 GMT
  host: www.aserto.com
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
- cert_expires: Mar 10 01:13:44 2027 GMT
  host: docs.aserto.com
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
- cert_expires: Jan 23 23:03:44 2027 GMT
  host: console.aserto.com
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
name: Aserto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aserto, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Aserto
provider_slug: aserto
slug: aserto-domain-security
source_filename: aserto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aserto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.aserto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:13:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: console.aserto.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:03:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aserto.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aserto/security/aserto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Authorization
- Fine-Grained Access Control
- RBAC
- ABAC
- ReBAC
- Policy
- OPA
- Cloud-Native
- Security
- Defunct
---
