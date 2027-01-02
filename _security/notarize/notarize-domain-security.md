---
api_specs:
- filename: notarize-cost-centers-api-openapi.yml
  format: yaml
  label: Notarize Cost Centers API
  slug: notarize-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-cost-centers-api-openapi.yml
- filename: notarize-documents-api-openapi.yml
  format: yaml
  label: Notarize Documents API
  slug: notarize-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-documents-api-openapi.yml
- filename: notarize-eligibilities-api-openapi.yml
  format: yaml
  label: Notarize Eligibilities API
  slug: notarize-eligibilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-eligibilities-api-openapi.yml
- filename: notarize-enote-api-openapi.yml
  format: yaml
  label: Notarize E Note API
  slug: notarize-enote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-enote-api-openapi.yml
- filename: notarize-integrations-api-openapi.yml
  format: yaml
  label: Notarize Integrations API
  slug: notarize-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-integrations-api-openapi.yml
- filename: notarize-notaries-api-openapi.yml
  format: yaml
  label: Notarize Notaries API
  slug: notarize-notaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-notaries-api-openapi.yml
- filename: notarize-notarization-records-api-openapi.yml
  format: yaml
  label: Notarize Notarization Records API
  slug: notarize-notarization-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-notarization-records-api-openapi.yml
- filename: notarize-oauth-2-0-api-openapi.yml
  format: yaml
  label: Notarize OAuth 2.0 API
  slug: notarize-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-oauth-2-0-api-openapi.yml
- filename: notarize-oid4vp-api-openapi.yml
  format: yaml
  label: Notarize OID4VP API
  slug: notarize-oid4vp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-oid4vp-api-openapi.yml
- filename: notarize-organizations-api-openapi.yml
  format: yaml
  label: Notarize Organizations API
  slug: notarize-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-organizations-api-openapi.yml
- filename: notarize-referrals-api-openapi.yml
  format: yaml
  label: Notarize Referrals API
  slug: notarize-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-referrals-api-openapi.yml
- filename: notarize-scim-api-openapi.yml
  format: yaml
  label: Notarize SCIM API
  slug: notarize-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-scim-api-openapi.yml
- filename: notarize-security-events-api-openapi.yml
  format: yaml
  label: Notarize Security Events API
  slug: notarize-security-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-security-events-api-openapi.yml
- filename: notarize-templates-api-openapi.yml
  format: yaml
  label: Notarize Templates API
  slug: notarize-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-templates-api-openapi.yml
- filename: notarize-title-agencies-api-openapi.yml
  format: yaml
  label: Notarize Title Agencies API
  slug: notarize-title-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-title-agencies-api-openapi.yml
- filename: notarize-transactions-api-openapi.yml
  format: yaml
  label: Notarize Transactions API
  slug: notarize-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-transactions-api-openapi.yml
- filename: notarize-webhooks-api-openapi.yml
  format: yaml
  label: Notarize Webhooks API
  slug: notarize-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize/openapi/notarize-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: proof.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - stripe
hosts:
- cert_expires: Jan 26 05:49:25 2027 GMT
  host: www.proof.com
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
- cert_expires: Feb 16 05:26:59 2027 GMT
  host: dev.proof.com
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
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.proof.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Notarize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notarize, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Notarize
provider_slug: notarize
slug: notarize-domain-security
source_filename: notarize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.proof.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 05:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.proof.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:26:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.proof.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: proof.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - stripe\n  mx:\
  \ 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notarize/security/notarize-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- PropTech
- Notarization
- Remote Online Notarization
- Identity Verification
- E-Signature
- Digital Credentials
- Real Estate
- Mortgage
- Legal Tech
---
