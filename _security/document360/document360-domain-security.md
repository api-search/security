---
api_specs:
- filename: document360-articles-api-openapi.yml
  format: yaml
  label: Document360 Articles API
  slug: document360-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-articles-api-openapi.yml
- filename: document360-categories-api-openapi.yml
  format: yaml
  label: Document360 Categories API
  slug: document360-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-categories-api-openapi.yml
- filename: document360-drive-api-openapi.yml
  format: yaml
  label: Document360 Drive API
  slug: document360-drive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-drive-api-openapi.yml
- filename: document360-project-versions-api-openapi.yml
  format: yaml
  label: Document360 Project Versions API
  slug: document360-project-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-project-versions-api-openapi.yml
- filename: document360-teams-api-openapi.yml
  format: yaml
  label: Document360 Teams API
  slug: document360-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-teams-api-openapi.yml
- filename: document360-users-api-openapi.yml
  format: yaml
  label: Document360 Users API
  slug: document360-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/document360/openapi/document360-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: document360.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 03:01:20 2027 GMT
  host: www.document360.com
  hsts: true
  hsts_max_age: 0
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
- cert_expires: Jan 24 12:19:12 2027 GMT
  host: document360.com
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 16:41:05 2027 GMT
  host: apidocs.document360.com
  hsts: true
  hsts_max_age: 31536000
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
name: Document360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Document360, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Document360
provider_slug: document360
slug: document360-domain-security
source_filename: document360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.document360.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 03:01:20 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: document360.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:19:12 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: apidocs.document360.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:41:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: document360.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/document360/security/document360-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Documentation
- Knowledge Base
- Software-as-a-Service
- Knowledge Management
- API Documentation
- Developer Portal
---
