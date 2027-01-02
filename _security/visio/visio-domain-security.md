---
api_specs:
- filename: visio-application-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Application API
  slug: visio-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-application-api-openapi.yml
- filename: visio-comments-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Comments API
  slug: visio-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-comments-api-openapi.yml
- filename: visio-documents-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Documents API
  slug: visio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-documents-api-openapi.yml
- filename: visio-hyperlinks-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Hyperlinks API
  slug: visio-hyperlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-hyperlinks-api-openapi.yml
- filename: visio-pages-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Pages API
  slug: visio-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-pages-api-openapi.yml
- filename: visio-shape-data-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Shape Data API
  slug: visio-shape-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-shape-data-api-openapi.yml
- filename: visio-shapes-api-openapi.yml
  format: yaml
  label: Microsoft Visio API Shapes API
  slug: visio-shapes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visio/openapi/visio-shapes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 contactemail "caarecordaware@microsoft.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: microsoft.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - facebook
  - google
  - hubspot
  - microsoft
  - openai
  - zoom
hosts:
- cert_expires: Jan 17 19:55:21 2027 GMT
  host: www.microsoft.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  8 00:23:13 2027 GMT
  host: learn.microsoft.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 15:19:48 2027 GMT
  host: graph.microsoft.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Microsoft Visio API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Microsoft Visio API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Microsoft Visio API
provider_slug: visio
slug: visio-domain-security
source_filename: visio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:55:21 2027 GMT\n  hsts: false\n- host: learn.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 00:23:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: graph.microsoft.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:19:48 2027 GMT\n  hsts: null\ndomains:\n- domain: microsoft.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/visio/security/visio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business Process
- Collaboration
- Diagramming
- Enterprise
- Flowcharts
- Microsoft 365
- Visualization
---
