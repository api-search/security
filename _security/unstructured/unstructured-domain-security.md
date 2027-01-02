---
api_specs:
- filename: unstructured-channels-api-openapi.yml
  format: yaml
  label: Unstructured Channels API
  slug: unstructured-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-channels-api-openapi.yml
- filename: unstructured-destinations-api-openapi.yml
  format: yaml
  label: Unstructured Destinations API
  slug: unstructured-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-destinations-api-openapi.yml
- filename: unstructured-general-api-openapi.yml
  format: yaml
  label: Unstructured General API
  slug: unstructured-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-general-api-openapi.yml
- filename: unstructured-jobs-api-openapi.yml
  format: yaml
  label: Unstructured Jobs API
  slug: unstructured-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-jobs-api-openapi.yml
- filename: unstructured-notifications-api-openapi.yml
  format: yaml
  label: Unstructured Notifications API
  slug: unstructured-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-notifications-api-openapi.yml
- filename: unstructured-sources-api-openapi.yml
  format: yaml
  label: Unstructured Sources API
  slug: unstructured-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-sources-api-openapi.yml
- filename: unstructured-templates-api-openapi.yml
  format: yaml
  label: Unstructured Templates API
  slug: unstructured-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-templates-api-openapi.yml
- filename: unstructured-workflow-channels-api-openapi.yml
  format: yaml
  label: Unstructured Workflow Channels API
  slug: unstructured-workflow-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-workflow-channels-api-openapi.yml
- filename: unstructured-workflows-api-openapi.yml
  format: yaml
  label: Unstructured Workflows API
  slug: unstructured-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unstructured/openapi/unstructured-workflows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  - 0 issue "globalsign.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unstructured.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: unstructuredapp.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 06:02:03 2027 GMT
  host: unstructured.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 21:06:26 2027 GMT
  host: docs.unstructured.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 08:02:05 2027 GMT
  host: platform.unstructuredapp.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unstructured Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unstructured, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Unstructured
provider_slug: unstructured
slug: unstructured-domain-security
source_filename: unstructured-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unstructured.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 06:02:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.unstructured.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:06:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: platform.unstructuredapp.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 08:02:05 2027 GMT\n  hsts: null\ndomains:\n- domain: unstructured.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  - 0 issue \"globalsign.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n\
  \  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: unstructuredapp.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unstructured/security/unstructured-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Document Processing
- ETL
- RAG
- LLM
- PDF
- OCR
- Data Ingestion
- Chunking
- Embeddings
- Artificial Intelligence
---
