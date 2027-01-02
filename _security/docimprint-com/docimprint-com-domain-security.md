---
api_specs:
- filename: docimprint-com-billing-api-openapi.yml
  format: yaml
  label: DocImprint Billing API
  slug: docimprint-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-billing-api-openapi.yml
- filename: docimprint-com-check-claims-api-openapi.yml
  format: yaml
  label: DocImprint Check Claims API
  slug: docimprint-com-check-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-check-claims-api-openapi.yml
- filename: docimprint-com-checkpoints-api-openapi.yml
  format: yaml
  label: DocImprint Checkpoints API
  slug: docimprint-com-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-checkpoints-api-openapi.yml
- filename: docimprint-com-collections-api-openapi.yml
  format: yaml
  label: DocImprint Collections API
  slug: docimprint-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-collections-api-openapi.yml
- filename: docimprint-com-describe-api-openapi.yml
  format: yaml
  label: DocImprint Describe API
  slug: docimprint-com-describe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-describe-api-openapi.yml
- filename: docimprint-com-extract-api-openapi.yml
  format: yaml
  label: DocImprint Extract API
  slug: docimprint-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-extract-api-openapi.yml
- filename: docimprint-com-feedback-api-openapi.yml
  format: yaml
  label: DocImprint Feedback API
  slug: docimprint-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-feedback-api-openapi.yml
- filename: docimprint-com-jobs-api-openapi.yml
  format: yaml
  label: DocImprint Jobs API
  slug: docimprint-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-jobs-api-openapi.yml
- filename: docimprint-com-keys-api-openapi.yml
  format: yaml
  label: DocImprint Keys API
  slug: docimprint-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-keys-api-openapi.yml
- filename: docimprint-com-monitor-api-openapi.yml
  format: yaml
  label: DocImprint Monitor API
  slug: docimprint-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-monitor-api-openapi.yml
- filename: docimprint-com-qa-api-openapi.yml
  format: yaml
  label: DocImprint Qa API
  slug: docimprint-com-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-qa-api-openapi.yml
- filename: docimprint-com-quickstart-api-openapi.yml
  format: yaml
  label: DocImprint Quickstart API
  slug: docimprint-com-quickstart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-quickstart-api-openapi.yml
- filename: docimprint-com-quota-api-openapi.yml
  format: yaml
  label: DocImprint Quota API
  slug: docimprint-com-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-quota-api-openapi.yml
- filename: docimprint-com-summarize-api-openapi.yml
  format: yaml
  label: DocImprint Summarize API
  slug: docimprint-com-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-summarize-api-openapi.yml
- filename: docimprint-com-translate-api-openapi.yml
  format: yaml
  label: DocImprint Translate API
  slug: docimprint-com-translate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docimprint-com/openapi/docimprint-com-translate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: docimprint.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 23:38:27 2027 GMT
  host: docimprint.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 17:33:01 2027 GMT
  host: api.docimprint.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DocImprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DocImprint, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DocImprint
provider_slug: docimprint-com
slug: docimprint-com-domain-security
source_filename: docimprint-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docimprint.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:38:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.docimprint.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 17:33:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docimprint.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docimprint-com/security/docimprint-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Documents
- Verification
- Cryptography
- Payments
- Company
---
