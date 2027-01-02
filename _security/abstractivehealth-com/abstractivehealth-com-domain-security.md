---
api_specs:
- filename: abstractivehealth-com-care-notifications-api-openapi.yml
  format: yaml
  label: Abstractive Health Care Notifications API
  slug: abstractivehealth-com-care-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-care-notifications-api-openapi.yml
- filename: abstractivehealth-com-get-token-api-openapi.yml
  format: yaml
  label: Abstractive Health Get Token API
  slug: abstractivehealth-com-get-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-get-token-api-openapi.yml
- filename: abstractivehealth-com-job-status-api-openapi.yml
  format: yaml
  label: Abstractive Health Job Status API
  slug: abstractivehealth-com-job-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-job-status-api-openapi.yml
- filename: abstractivehealth-com-push-document-api-openapi.yml
  format: yaml
  label: Abstractive Health Push Document API
  slug: abstractivehealth-com-push-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-push-document-api-openapi.yml
- filename: abstractivehealth-com-question-answering-api-openapi.yml
  format: yaml
  label: Abstractive Health Question Answering API
  slug: abstractivehealth-com-question-answering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-question-answering-api-openapi.yml
- filename: abstractivehealth-com-request-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Request Summary API
  slug: abstractivehealth-com-request-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-request-summary-api-openapi.yml
- filename: abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Patient Docs API
  slug: abstractivehealth-com-retrieve-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-patient-docs-api-openapi.yml
- filename: abstractivehealth-com-retrieve-summary-api-openapi.yml
  format: yaml
  label: Abstractive Health Retrieve Summary API
  slug: abstractivehealth-com-retrieve-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-retrieve-summary-api-openapi.yml
- filename: abstractivehealth-com-search-patient-api-openapi.yml
  format: yaml
  label: Abstractive Health Search Patient API
  slug: abstractivehealth-com-search-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-search-patient-api-openapi.yml
- filename: abstractivehealth-com-upload-patient-docs-api-openapi.yml
  format: yaml
  label: Abstractive Health Upload Patient Docs API
  slug: abstractivehealth-com-upload-patient-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractivehealth-com/openapi/abstractivehealth-com-upload-patient-docs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abstractivehealth.com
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
- cert_expires: Feb 16 12:53:17 2027 GMT
  host: abstractivehealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Abstractive Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abstractive Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Abstractive Health
provider_slug: abstractivehealth-com
slug: abstractivehealth-com-domain-security
source_filename: abstractivehealth-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abstractivehealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:53:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: abstractivehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abstractivehealth-com/security/abstractivehealth-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Health Information Exchange
- Medical Records
- Clinical AI
- AI Summarization
- FHIR
- Carequality
---
