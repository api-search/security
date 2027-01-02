---
api_specs:
- filename: affinda-documents-api-openapi.yml
  format: yaml
  label: Affinda Documents API
  slug: affinda-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-documents-api-openapi.yml
- filename: affinda-document-types-api-openapi.yml
  format: yaml
  label: Affinda Document Types API
  slug: affinda-document-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-document-types-api-openapi.yml
- filename: affinda-workspaces-api-openapi.yml
  format: yaml
  label: Affinda Workspaces API
  slug: affinda-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-workspaces-api-openapi.yml
- filename: affinda-organizations-api-openapi.yml
  format: yaml
  label: Affinda Organizations API
  slug: affinda-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-organizations-api-openapi.yml
- filename: affinda-data-sources-api-openapi.yml
  format: yaml
  label: Affinda Data Sources API
  slug: affinda-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-data-sources-api-openapi.yml
- filename: affinda-annotations-api-openapi.yml
  format: yaml
  label: Affinda Annotations API
  slug: affinda-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-annotations-api-openapi.yml
- filename: affinda-validation-results-api-openapi.yml
  format: yaml
  label: Affinda Validation Results API
  slug: affinda-validation-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-validation-results-api-openapi.yml
- filename: affinda-tags-api-openapi.yml
  format: yaml
  label: Affinda Tags API
  slug: affinda-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-tags-api-openapi.yml
- filename: affinda-usage-api-openapi.yml
  format: yaml
  label: Affinda Usage API
  slug: affinda-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-usage-api-openapi.yml
- filename: affinda-webhooks-api-openapi.yml
  format: yaml
  label: Affinda Webhooks API
  slug: affinda-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-webhooks-api-openapi.yml
- filename: affinda-search-match-api-openapi.yml
  format: yaml
  label: Affinda Search and Match API
  slug: affinda-search-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-search-match-api-openapi.yml
- filename: affinda-add-x-hidden-to-endpoints-api-openapi.yml
  format: yaml
  label: Affinda Add x-hidden to endpoints API
  slug: affinda-add-x-hidden-to-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-add-x-hidden-to-endpoints-api-openapi.yml
- filename: affinda-deprecated-end-points-api-openapi.yml
  format: yaml
  label: Affinda Deprecated End Points API
  slug: affinda-deprecated-end-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-deprecated-end-points-api-openapi.yml
- filename: affinda-document-api-extractor-api-openapi.yml
  format: yaml
  label: Affinda Document API - Extractor API
  slug: affinda-document-api-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-document-api-extractor-api-openapi.yml
- filename: affinda-document-api-splitting-api-openapi.yml
  format: yaml
  label: Affinda Document API - Splitting API
  slug: affinda-document-api-splitting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-document-api-splitting-api-openapi.yml
- filename: affinda-organization-api-invitation-api-openapi.yml
  format: yaml
  label: Affinda Organization API - Invitation API
  slug: affinda-organization-api-invitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinda/openapi/affinda-organization-api-invitation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:netops@draftable.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: affinda.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - notion
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Jan 26 02:01:15 2027 GMT
  host: www.affinda.com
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
- cert_expires: Jan 28 05:39:57 2027 GMT
  host: docs.affinda.com
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Affinda Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affinda, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Affinda
provider_slug: affinda
slug: affinda-domain-security
source_filename: affinda-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.affinda.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 02:01:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.affinda.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:39:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: affinda.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:netops@draftable.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n \
  \ - atlassian\n  - google\n  - miro\n  - notion\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affinda/security/affinda-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Document Processing
- Intelligent Document Processing
- OCR
- Resume Parsing
- Invoice Parsing
- Receipt Parsing
- Document Extraction
- Document Classification
- Document Splitting
- Recruiting
- Banking
- Insurance
- Logistics
- Healthcare
- Government
---
