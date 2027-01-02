---
api_specs:
- filename: paperform-coupons-api-openapi.yml
  format: yaml
  label: Paperform Coupons API
  slug: paperform-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-coupons-api-openapi.yml
- filename: paperform-files-api-openapi.yml
  format: yaml
  label: Paperform Files API
  slug: paperform-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-files-api-openapi.yml
- filename: paperform-form-fields-api-openapi.yml
  format: yaml
  label: Paperform Form Fields API
  slug: paperform-form-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-form-fields-api-openapi.yml
- filename: paperform-forms-api-openapi.yml
  format: yaml
  label: Paperform Forms API
  slug: paperform-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-forms-api-openapi.yml
- filename: paperform-papersign-documents-api-openapi.yml
  format: yaml
  label: Paperform Papersign Documents API
  slug: paperform-papersign-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-papersign-documents-api-openapi.yml
- filename: paperform-papersign-folders-api-openapi.yml
  format: yaml
  label: Paperform Papersign Folders API
  slug: paperform-papersign-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-papersign-folders-api-openapi.yml
- filename: paperform-papersign-spaces-api-openapi.yml
  format: yaml
  label: Paperform Papersign Spaces API
  slug: paperform-papersign-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-papersign-spaces-api-openapi.yml
- filename: paperform-papersign-webhooks-api-openapi.yml
  format: yaml
  label: Paperform Papersign Webhooks API
  slug: paperform-papersign-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-papersign-webhooks-api-openapi.yml
- filename: paperform-partial-submissions-api-openapi.yml
  format: yaml
  label: Paperform Partial Submissions API
  slug: paperform-partial-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-partial-submissions-api-openapi.yml
- filename: paperform-products-api-openapi.yml
  format: yaml
  label: Paperform Products API
  slug: paperform-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-products-api-openapi.yml
- filename: paperform-spaces-api-openapi.yml
  format: yaml
  label: Paperform Spaces API
  slug: paperform-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-spaces-api-openapi.yml
- filename: paperform-submissions-api-openapi.yml
  format: yaml
  label: Paperform Submissions API
  slug: paperform-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-submissions-api-openapi.yml
- filename: paperform-translations-api-openapi.yml
  format: yaml
  label: Paperform Translations API
  slug: paperform-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-translations-api-openapi.yml
- filename: paperform-webhooks-api-openapi.yml
  format: yaml
  label: Paperform Webhooks API
  slug: paperform-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paperform/openapi/paperform-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paperform.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - hubspot
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readme.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jun 28 10:13:58 2027 GMT
  host: paperform.co
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 18:12:49 2027 GMT
  host: paperform.readme.io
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
- cert_expires: Jun 28 10:13:58 2027 GMT
  host: api.paperform.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paperform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paperform, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Paperform
provider_slug: paperform
slug: paperform-domain-security
source_filename: paperform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: paperform.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 10:13:58 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: paperform.readme.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:12:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.paperform.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 28 10:13:58 2027 GMT\n  hsts: null\ndomains:\n- domain: paperform.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - hubspot\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: readme.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paperform/security/paperform-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Payments
- Submissions
- Surveys
- E-Signature
- Webhook
- No-Code
---
