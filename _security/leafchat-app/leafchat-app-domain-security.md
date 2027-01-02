---
api_specs:
- filename: leafchat-app-documents-api-openapi.yml
  format: yaml
  label: leafchat Documents API
  slug: leafchat-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-documents-api-openapi.yml
- filename: leafchat-app-drafts-api-openapi.yml
  format: yaml
  label: leafchat Drafts API
  slug: leafchat-app-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-drafts-api-openapi.yml
- filename: leafchat-app-folders-api-openapi.yml
  format: yaml
  label: leafchat Folders API
  slug: leafchat-app-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-folders-api-openapi.yml
- filename: leafchat-app-sources-api-openapi.yml
  format: yaml
  label: leafchat Sources API
  slug: leafchat-app-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-sources-api-openapi.yml
- filename: leafchat-app-sync-api-openapi.yml
  format: yaml
  label: leafchat Sync API
  slug: leafchat-app-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leafchat-app/openapi/leafchat-app-sync-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: leafchat.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 12:15:43 2027 GMT
  host: leafchat.app
  hsts: false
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
- cert_expires: Feb 16 12:15:43 2027 GMT
  host: api.leafchat.app
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: leafchat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for leafchat, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: leafchat
provider_slug: leafchat-app
slug: leafchat-app-domain-security
source_filename: leafchat-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leafchat.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:15:43 2027 GMT\n  hsts: false\n- host: api.leafchat.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 12:15:43 2027 GMT\n  hsts: null\ndomains:\n- domain: leafchat.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leafchat-app/security/leafchat-app-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Chatbots
- Customer Service
- Automation
- Software-as-a-Service
---
