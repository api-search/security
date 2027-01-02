---
api_specs:
- filename: web-of-science-apis-citations-api-openapi.yml
  format: yaml
  label: Web of Science APIs Citations API
  slug: web-of-science-apis-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-citations-api-openapi.yml
- filename: web-of-science-apis-documents-api-openapi.yml
  format: yaml
  label: Web of Science APIs Documents API
  slug: web-of-science-apis-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-documents-api-openapi.yml
- filename: web-of-science-apis-journals-api-openapi.yml
  format: yaml
  label: Web of Science APIs Journals API
  slug: web-of-science-apis-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-journals-api-openapi.yml
- filename: web-of-science-apis-records-api-openapi.yml
  format: yaml
  label: Web of Science APIs Records API
  slug: web-of-science-apis-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-records-api-openapi.yml
- filename: web-of-science-apis-reports-api-openapi.yml
  format: yaml
  label: Web of Science APIs Reports API
  slug: web-of-science-apis-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-reports-api-openapi.yml
- filename: web-of-science-apis-search-api-openapi.yml
  format: yaml
  label: Web of Science APIs Search API
  slug: web-of-science-apis-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/web-of-science-apis/openapi/web-of-science-apis-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clarivate.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - cisco
  - google
  - stripe
  - webex
hosts:
- cert_expires: Jan 20 10:06:10 2027 GMT
  host: clarivate.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: developer.clarivate.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 13 09:16:03 2027 GMT
  host: api.clarivate.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Web of Science APIs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Web of Science APIs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Web of Science APIs
provider_slug: web-of-science-apis
slug: web-of-science-apis-domain-security
source_filename: web-of-science-apis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clarivate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:06:10 2027 GMT\n  hsts: null\n- host: developer.clarivate.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: false\n- host: api.clarivate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 09:16:03 2027 GMT\n  hsts: false\ndomains:\n- domain: clarivate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - cisco\n  - google\n  - stripe\n  - webex\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/web-of-science-apis/security/web-of-science-apis-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Research
- Academic
- Bibliometrics
- Citations
- Science
- Scholarly
---
