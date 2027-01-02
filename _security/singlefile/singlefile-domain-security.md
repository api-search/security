---
api_specs:
- filename: singlefile-documents-api-openapi.yml
  format: yaml
  label: SingleFile Documents API
  slug: singlefile-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-documents-api-openapi.yml
- filename: singlefile-entities-api-openapi.yml
  format: yaml
  label: SingleFile Entities API
  slug: singlefile-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-entities-api-openapi.yml
- filename: singlefile-jurisdictions-api-openapi.yml
  format: yaml
  label: SingleFile Jurisdictions API
  slug: singlefile-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-jurisdictions-api-openapi.yml
- filename: singlefile-orders-api-openapi.yml
  format: yaml
  label: SingleFile Orders API
  slug: singlefile-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-orders-api-openapi.yml
- filename: singlefile-organizations-api-openapi.yml
  format: yaml
  label: SingleFile Organizations API
  slug: singlefile-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-organizations-api-openapi.yml
- filename: singlefile-schemas-api-openapi.yml
  format: yaml
  label: SingleFile Schemas API
  slug: singlefile-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-schemas-api-openapi.yml
- filename: singlefile-tasks-api-openapi.yml
  format: yaml
  label: SingleFile Tasks API
  slug: singlefile-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefile/openapi/singlefile-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: singlefile.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - slack
  - stripe
hosts:
- cert_expires: Jun  3 06:18:41 2027 GMT
  host: www.singlefile.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 08:13:08 2027 GMT
  host: docs.singlefile.ai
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
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.demo.singlefile.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SingleFile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SingleFile, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SingleFile
provider_slug: singlefile
slug: singlefile-domain-security
source_filename: singlefile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.singlefile.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 06:18:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.singlefile.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:13:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.demo.singlefile.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: singlefile.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue\
  \ \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/singlefile/security/singlefile-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Compliance
- Legal
- Entity Management
- Corporate Compliance
- Registered Agent
- Business Filings
- Regulatory
- Webhook
- OAuth
- Authentication
---
