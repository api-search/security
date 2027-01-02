---
api_specs:
- filename: notarize-com-cost-centers-api-openapi.yml
  format: yaml
  label: Notarize Cost Centers API
  slug: notarize-com-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-cost-centers-api-openapi.yml
- filename: notarize-com-documents-api-openapi.yml
  format: yaml
  label: Notarize Documents API
  slug: notarize-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-documents-api-openapi.yml
- filename: notarize-com-eligibilities-api-openapi.yml
  format: yaml
  label: Notarize Eligibilities API
  slug: notarize-com-eligibilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-eligibilities-api-openapi.yml
- filename: notarize-com-enote-api-openapi.yml
  format: yaml
  label: Notarize E Note API
  slug: notarize-com-enote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-enote-api-openapi.yml
- filename: notarize-com-integrations-api-openapi.yml
  format: yaml
  label: Notarize Integrations API
  slug: notarize-com-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-integrations-api-openapi.yml
- filename: notarize-com-notaries-api-openapi.yml
  format: yaml
  label: Notarize Notaries API
  slug: notarize-com-notaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-notaries-api-openapi.yml
- filename: notarize-com-notarization-records-api-openapi.yml
  format: yaml
  label: Notarize Notarization Records API
  slug: notarize-com-notarization-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-notarization-records-api-openapi.yml
- filename: notarize-com-oauth-2-0-api-openapi.yml
  format: yaml
  label: Notarize OAuth 2.0 API
  slug: notarize-com-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-oauth-2-0-api-openapi.yml
- filename: notarize-com-oid4vp-api-openapi.yml
  format: yaml
  label: Notarize OID4VP API
  slug: notarize-com-oid4vp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-oid4vp-api-openapi.yml
- filename: notarize-com-organizations-api-openapi.yml
  format: yaml
  label: Notarize Organizations API
  slug: notarize-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-organizations-api-openapi.yml
- filename: notarize-com-referrals-api-openapi.yml
  format: yaml
  label: Notarize Referrals API
  slug: notarize-com-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-referrals-api-openapi.yml
- filename: notarize-com-scim-api-openapi.yml
  format: yaml
  label: Notarize SCIM API
  slug: notarize-com-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-scim-api-openapi.yml
- filename: notarize-com-security-events-api-openapi.yml
  format: yaml
  label: Notarize Security Events API
  slug: notarize-com-security-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-security-events-api-openapi.yml
- filename: notarize-com-templates-api-openapi.yml
  format: yaml
  label: Notarize Templates API
  slug: notarize-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-templates-api-openapi.yml
- filename: notarize-com-title-agencies-api-openapi.yml
  format: yaml
  label: Notarize Title Agencies API
  slug: notarize-com-title-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-title-agencies-api-openapi.yml
- filename: notarize-com-transactions-api-openapi.yml
  format: yaml
  label: Notarize Transactions API
  slug: notarize-com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-transactions-api-openapi.yml
- filename: notarize-com-webhooks-api-openapi.yml
  format: yaml
  label: Notarize Webhooks API
  slug: notarize-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notarize-com/openapi/notarize-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "identrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: notarize.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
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
- cert_expires: Feb  9 17:16:38 2027 GMT
  host: notarize.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: api.proof.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Notarize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notarize, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Notarize
provider_slug: notarize-com
slug: notarize-com-domain-security
source_filename: notarize-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: notarize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 17:16:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.proof.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: notarize.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"identrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: proof.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notarize-com/security/notarize-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Notarization
- Legal Tech
- Software-as-a-Service
- Digital Signature
---
