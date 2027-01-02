---
api_specs:
- filename: eigenpal-metadata-api-openapi.yml
  format: yaml
  label: Eigenpal Metadata API
  slug: eigenpal-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-metadata-api-openapi.yml
- filename: eigenpal-reviews-api-openapi.yml
  format: yaml
  label: Eigenpal Reviews API
  slug: eigenpal-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-reviews-api-openapi.yml
- filename: eigenpal-runs-api-openapi.yml
  format: yaml
  label: Eigenpal Runs API
  slug: eigenpal-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-runs-api-openapi.yml
- filename: eigenpal-email-servers-api-openapi.yml
  format: yaml
  label: Eigenpal Email servers API
  slug: eigenpal-email-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-email-servers-api-openapi.yml
- filename: eigenpal-folders-api-openapi.yml
  format: yaml
  label: Eigenpal Folders API
  slug: eigenpal-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-folders-api-openapi.yml
- filename: eigenpal-human-reviews-api-openapi.yml
  format: yaml
  label: Eigenpal Human reviews API
  slug: eigenpal-human-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-human-reviews-api-openapi.yml
- filename: eigenpal-models-api-openapi.yml
  format: yaml
  label: Eigenpal Models API
  slug: eigenpal-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-models-api-openapi.yml
- filename: eigenpal-templates-api-openapi.yml
  format: yaml
  label: Eigenpal Templates API
  slug: eigenpal-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-templates-api-openapi.yml
- filename: eigenpal-anonymizer-api-openapi.yml
  format: yaml
  label: Eigenpal Anonymizer API
  slug: eigenpal-anonymizer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-anonymizer-api-openapi.yml
- filename: eigenpal-automations-api-openapi.yml
  format: yaml
  label: Eigenpal Automations API
  slug: eigenpal-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-automations-api-openapi.yml
- filename: eigenpal-evaluation-api-openapi.yml
  format: yaml
  label: Eigenpal Evaluation API
  slug: eigenpal-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-evaluation-api-openapi.yml
- filename: eigenpal-files-api-openapi.yml
  format: yaml
  label: Eigenpal Files API
  slug: eigenpal-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-files-api-openapi.yml
- filename: eigenpal-projects-api-openapi.yml
  format: yaml
  label: Eigenpal Projects API
  slug: eigenpal-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-projects-api-openapi.yml
- filename: eigenpal-promotion-api-openapi.yml
  format: yaml
  label: Eigenpal Promotion API
  slug: eigenpal-promotion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-promotion-api-openapi.yml
- filename: eigenpal-variables-api-openapi.yml
  format: yaml
  label: Eigenpal Variables API
  slug: eigenpal-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eigenpal/openapi/eigenpal-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: eigenpal.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 06:25:16 2027 GMT
  host: www.eigenpal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 00:22:31 2027 GMT
  host: docs.eigenpal.com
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
- cert_expires: Feb 11 06:25:16 2027 GMT
  host: studio.eigenpal.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Eigenpal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eigenpal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Eigenpal
provider_slug: eigenpal
slug: eigenpal-domain-security
source_filename: eigenpal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.eigenpal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:25:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.eigenpal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 00:22:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: studio.eigenpal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 06:25:16 2027 GMT\n  hsts: null\ndomains:\n- domain: eigenpal.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n \
  \ spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eigenpal/security/eigenpal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Document Processing
- Artificial Intelligence
- Workflow Automation
- Machine Learning
- Data Extraction
- OCR
- Developer Tools
- Enterprise
---
