---
api_specs:
- filename: kita-applications-api-openapi.yml
  format: yaml
  label: Kita Applications API
  slug: kita-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-applications-api-openapi.yml
- filename: kita-batch-api-openapi.yml
  format: yaml
  label: Kita Batch API
  slug: kita-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-batch-api-openapi.yml
- filename: kita-conversation-api-openapi.yml
  format: yaml
  label: Kita Conversation API
  slug: kita-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-conversation-api-openapi.yml
- filename: kita-credit-api-openapi.yml
  format: yaml
  label: Kita Credit API
  slug: kita-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-credit-api-openapi.yml
- filename: kita-documents-api-openapi.yml
  format: yaml
  label: Kita Documents API
  slug: kita-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-documents-api-openapi.yml
- filename: kita-exports-api-openapi.yml
  format: yaml
  label: Kita Exports API
  slug: kita-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-exports-api-openapi.yml
- filename: kita-folders-api-openapi.yml
  format: yaml
  label: Kita Folders API
  slug: kita-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-folders-api-openapi.yml
- filename: kita-memo-api-openapi.yml
  format: yaml
  label: Kita Memo API
  slug: kita-memo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-memo-api-openapi.yml
- filename: kita-processing-api-openapi.yml
  format: yaml
  label: Kita Processing API
  slug: kita-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-processing-api-openapi.yml
- filename: kita-results-api-openapi.yml
  format: yaml
  label: Kita Results API
  slug: kita-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-results-api-openapi.yml
- filename: kita-schemas-api-openapi.yml
  format: yaml
  label: Kita Schemas API
  slug: kita-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-schemas-api-openapi.yml
- filename: kita-transcripts-api-openapi.yml
  format: yaml
  label: Kita Transcripts API
  slug: kita-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-transcripts-api-openapi.yml
- filename: kita-verification-api-openapi.yml
  format: yaml
  label: Kita Verification API
  slug: kita-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-verification-api-openapi.yml
- filename: kita-webhooks-api-openapi.yml
  format: yaml
  label: Kita Webhooks API
  slug: kita-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kita/openapi/kita-webhooks-api-openapi.yml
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
  domain: kita.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usekita.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 05:58:55 2027 GMT
  host: www.kita.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 17:03:23 2027 GMT
  host: underwriter.kita.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 05:02:46 2027 GMT
  host: portal.usekita.com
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
name: Kita Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kita, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kita
provider_slug: kita
slug: kita-domain-security
source_filename: kita-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kita.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:58:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: underwriter.kita.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 17:03:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: portal.usekita.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 05:02:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kita.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: usekita.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kita/security/kita-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Lending
- Underwriting
- Credit Scoring
- Document Intelligence
- Document Extraction
- Fraud Prevention
- Artificial Intelligence
- Computer Vision
- Emerging Markets
- Loan Origination
---
