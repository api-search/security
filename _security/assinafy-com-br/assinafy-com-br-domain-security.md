---
api_specs:
- filename: assinafy-com-br-accounts-api-openapi.yml
  format: yaml
  label: Assinafy Accounts API
  slug: assinafy-com-br-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-accounts-api-openapi.yml
- filename: assinafy-com-br-assignments-api-openapi.yml
  format: yaml
  label: Assinafy Assignments API
  slug: assinafy-com-br-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-assignments-api-openapi.yml
- filename: assinafy-com-br-authentication-api-openapi.yml
  format: yaml
  label: Assinafy Authentication API
  slug: assinafy-com-br-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-authentication-api-openapi.yml
- filename: assinafy-com-br-contracts-api-openapi.yml
  format: yaml
  label: Assinafy Contracts API
  slug: assinafy-com-br-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-contracts-api-openapi.yml
- filename: assinafy-com-br-documents-api-openapi.yml
  format: yaml
  label: Assinafy Documents API
  slug: assinafy-com-br-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-documents-api-openapi.yml
- filename: assinafy-com-br-fields-api-openapi.yml
  format: yaml
  label: Assinafy Fields API
  slug: assinafy-com-br-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-fields-api-openapi.yml
- filename: assinafy-com-br-oauth-api-openapi.yml
  format: yaml
  label: Assinafy OAuth API
  slug: assinafy-com-br-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-oauth-api-openapi.yml
- filename: assinafy-com-br-signers-api-openapi.yml
  format: yaml
  label: Assinafy Signers API
  slug: assinafy-com-br-signers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-signers-api-openapi.yml
- filename: assinafy-com-br-signing-api-openapi.yml
  format: yaml
  label: Assinafy Signing API
  slug: assinafy-com-br-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-signing-api-openapi.yml
- filename: assinafy-com-br-tags-api-openapi.yml
  format: yaml
  label: Assinafy Tags API
  slug: assinafy-com-br-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-tags-api-openapi.yml
- filename: assinafy-com-br-templates-api-openapi.yml
  format: yaml
  label: Assinafy Templates API
  slug: assinafy-com-br-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-templates-api-openapi.yml
- filename: assinafy-com-br-users-api-openapi.yml
  format: yaml
  label: Assinafy Users API
  slug: assinafy-com-br-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-users-api-openapi.yml
- filename: assinafy-com-br-webhook-payloads-api-openapi.yml
  format: yaml
  label: Assinafy Webhook Payloads API
  slug: assinafy-com-br-webhook-payloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-webhook-payloads-api-openapi.yml
- filename: assinafy-com-br-webhooks-api-openapi.yml
  format: yaml
  label: Assinafy Webhooks API
  slug: assinafy-com-br-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assinafy-com-br/openapi/assinafy-com-br-webhooks-api-openapi.yml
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
  domain: assinafy.com.br
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - postman
hosts:
- cert_expires: Feb 20 22:45:23 2027 GMT
  host: assinafy.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 22:45:23 2027 GMT
  host: www.assinafy.com.br
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 22:45:23 2027 GMT
  host: api.assinafy.com.br
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Assinafy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Assinafy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Assinafy
provider_slug: assinafy-com-br
slug: assinafy-com-br-domain-security
source_filename: assinafy-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: assinafy.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:45:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.assinafy.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:45:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.assinafy.com.br\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 22:45:23 2027 GMT\n  hsts: false\ndomains:\n- domain: assinafy.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - facebook\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/assinafy-com-br/security/assinafy-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Signature
- Document Management
- Brazil
- Free
---
