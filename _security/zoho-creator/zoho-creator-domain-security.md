---
api_specs:
- filename: zoho-creator-bulk-insert-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Bulk Insert APIs API
  slug: zoho-creator-bulk-insert-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-bulk-insert-apis-api-openapi.yml
- filename: zoho-creator-bulk-read-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Bulk Read APIs API
  slug: zoho-creator-bulk-read-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-bulk-read-apis-api-openapi.yml
- filename: zoho-creator-data-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Data APIs API
  slug: zoho-creator-data-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-data-apis-api-openapi.yml
- filename: zoho-creator-file-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator File APIs API
  slug: zoho-creator-file-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-file-apis-api-openapi.yml
- filename: zoho-creator-meta-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Meta APIs API
  slug: zoho-creator-meta-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-meta-apis-api-openapi.yml
- filename: zoho-creator-publish-apis-api-openapi.yml
  format: yaml
  label: Zoho Creator Publish APIs API
  slug: zoho-creator-publish-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-creator/openapi/zoho-creator-publish-apis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zoho.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - hubspot
  - openai
  - postman
  - zoom
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zohoapis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - postman
  - zoom
hosts:
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: www.zoho.com
  hsts: true
  hsts_max_age: 64072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: www.zohoapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: zohoapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zoho Creator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoho Creator, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Zoho Creator
provider_slug: zoho-creator
slug: zoho-creator-domain-security
source_filename: zoho-creator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zoho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 64072000\n- host: www.zohoapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\n- host: zohoapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: zoho.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zohoapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - postman\n  - zoom\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoho-creator/security/zoho-creator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Low-Code
- Application Development
- No-Code
- Forms
- Records
- Workflows
- Database
- CRUD
- Business Applications
---
