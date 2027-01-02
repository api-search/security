---
api_specs:
- filename: templafy-datasourcefields-api-openapi.yml
  format: yaml
  label: Templafy DataSourceFields API
  slug: templafy-datasourcefields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourcefields-api-openapi.yml
- filename: templafy-datasourceitemfields-api-openapi.yml
  format: yaml
  label: Templafy DataSourceItemFields API
  slug: templafy-datasourceitemfields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourceitemfields-api-openapi.yml
- filename: templafy-datasourceitems-api-openapi.yml
  format: yaml
  label: Templafy DataSourceItems API
  slug: templafy-datasourceitems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-datasourceitems-api-openapi.yml
- filename: templafy-documents-api-openapi.yml
  format: yaml
  label: Templafy Documents API
  slug: templafy-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-documents-api-openapi.yml
- filename: templafy-emailelements-api-openapi.yml
  format: yaml
  label: Templafy EmailElements API
  slug: templafy-emailelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-emailelements-api-openapi.yml
- filename: templafy-folders-api-openapi.yml
  format: yaml
  label: Templafy Folders API
  slug: templafy-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-folders-api-openapi.yml
- filename: templafy-images-api-openapi.yml
  format: yaml
  label: Templafy Images API
  slug: templafy-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-images-api-openapi.yml
- filename: templafy-libraries-api-openapi.yml
  format: yaml
  label: Templafy Libraries API
  slug: templafy-libraries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-libraries-api-openapi.yml
- filename: templafy-links-api-openapi.yml
  format: yaml
  label: Templafy Links API
  slug: templafy-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-links-api-openapi.yml
- filename: templafy-presentations-api-openapi.yml
  format: yaml
  label: Templafy Presentations API
  slug: templafy-presentations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-presentations-api-openapi.yml
- filename: templafy-slideelements-api-openapi.yml
  format: yaml
  label: Templafy SlideElements API
  slug: templafy-slideelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-slideelements-api-openapi.yml
- filename: templafy-slides-api-openapi.yml
  format: yaml
  label: Templafy Slides API
  slug: templafy-slides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-slides-api-openapi.yml
- filename: templafy-spaces-api-openapi.yml
  format: yaml
  label: Templafy Spaces API
  slug: templafy-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-spaces-api-openapi.yml
- filename: templafy-spreadsheets-api-openapi.yml
  format: yaml
  label: Templafy Spreadsheets API
  slug: templafy-spreadsheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-spreadsheets-api-openapi.yml
- filename: templafy-textelements-api-openapi.yml
  format: yaml
  label: Templafy TextElements API
  slug: templafy-textelements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-textelements-api-openapi.yml
- filename: templafy-pdfs-api-openapi.yml
  format: yaml
  label: Templafy Pdfs API
  slug: templafy-pdfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-pdfs-api-openapi.yml
- filename: templafy-data-sources-api-openapi.yml
  format: yaml
  label: Templafy Data Sources API
  slug: templafy-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/templafy/openapi/templafy-data-sources-api-openapi.yml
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
  domain: templafy.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - facebook
  - google
  - openai
hosts:
- cert_expires: Feb  1 20:50:54 2027 GMT
  host: www.templafy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 07:42:04 2027 GMT
  host: api.templafy.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Templafy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Templafy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Templafy
provider_slug: templafy
slug: templafy-domain-security
source_filename: templafy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.templafy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:50:54 2027 GMT\n  hsts: false\n- host: api.templafy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 07:42:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: templafy.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/templafy/security/templafy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Document Generation
- Templates
- Content Management
- Digital Asset Management
- Document Automation
- Productivity
- Enterprise
- Software-as-a-Service
---
