---
api_specs:
- filename: smartling-account-projects-api-openapi.yml
  format: yaml
  label: Smartling Account & Projects API
  slug: smartling-account-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-account-projects-api-openapi.yml
- filename: smartling-attachments-api-openapi.yml
  format: yaml
  label: Smartling Attachments API
  slug: smartling-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-attachments-api-openapi.yml
- filename: smartling-authentication-api-openapi.yml
  format: yaml
  label: Smartling Authentication API
  slug: smartling-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-authentication-api-openapi.yml
- filename: smartling-content-search-api-openapi.yml
  format: yaml
  label: Smartling Content Search API
  slug: smartling-content-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-content-search-api-openapi.yml
- filename: smartling-context-api-openapi.yml
  format: yaml
  label: Smartling Context API
  slug: smartling-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-context-api-openapi.yml
- filename: smartling-estimates-api-openapi.yml
  format: yaml
  label: Smartling Estimates API
  slug: smartling-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-estimates-api-openapi.yml
- filename: smartling-files-api-openapi.yml
  format: yaml
  label: Smartling Files API
  slug: smartling-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-files-api-openapi.yml
- filename: smartling-gdn-url-management-api-openapi.yml
  format: yaml
  label: Smartling GDN url management API
  slug: smartling-gdn-url-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-gdn-url-management-api-openapi.yml
- filename: smartling-jobs-api-openapi.yml
  format: yaml
  label: Smartling Jobs API
  slug: smartling-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-jobs-api-openapi.yml
- filename: smartling-language-detection-api-openapi.yml
  format: yaml
  label: Smartling Language Detection API
  slug: smartling-language-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-language-detection-api-openapi.yml
- filename: smartling-locales-api-openapi.yml
  format: yaml
  label: Smartling Locales API
  slug: smartling-locales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-locales-api-openapi.yml
- filename: smartling-machine-translation-mt-api-openapi.yml
  format: yaml
  label: Smartling Machine Translation (MT) API
  slug: smartling-machine-translation-mt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-machine-translation-mt-api-openapi.yml
- filename: smartling-people-api-openapi.yml
  format: yaml
  label: Smartling People API
  slug: smartling-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-people-api-openapi.yml
- filename: smartling-reports-api-openapi.yml
  format: yaml
  label: Smartling Reports API
  slug: smartling-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-reports-api-openapi.yml
- filename: smartling-strings-api-openapi.yml
  format: yaml
  label: Smartling Strings API
  slug: smartling-strings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-strings-api-openapi.yml
- filename: smartling-tags-api-openapi.yml
  format: yaml
  label: Smartling Tags API
  slug: smartling-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-tags-api-openapi.yml
- filename: smartling-vendors-api-openapi.yml
  format: yaml
  label: Smartling Vendors API
  slug: smartling-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-vendors-api-openapi.yml
- filename: smartling-workflow-assignment-api-openapi.yml
  format: yaml
  label: Smartling Workflow Assignment API
  slug: smartling-workflow-assignment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartling/openapi/smartling-workflow-assignment-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartling.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Jan 31 20:06:27 2027 GMT
  host: www.smartling.com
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
- cert_expires: Jan 18 04:18:49 2027 GMT
  host: api-reference.smartling.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.smartling.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smartling Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smartling, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smartling
provider_slug: smartling
slug: smartling-domain-security
source_filename: smartling-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smartling.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-reference.smartling.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 04:18:49 2027 GMT\n  hsts: false\n- host: api.smartling.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: smartling.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartling/security/smartling-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Localization
- Translation
- TMS
- LinguisticAI
- Neural MT
- Enterprise
- REST
---
