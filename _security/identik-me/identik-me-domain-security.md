---
api_specs:
- filename: identik-me-document-api-openapi.yml
  format: yaml
  label: identik-me Document API
  slug: identik-me-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-document-api-openapi.yml
- filename: identik-me-document-fields-api-openapi.yml
  format: yaml
  label: identik-me Document Fields API
  slug: identik-me-document-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-document-fields-api-openapi.yml
- filename: identik-me-document-recipients-api-openapi.yml
  format: yaml
  label: identik-me Document Recipients API
  slug: identik-me-document-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-document-recipients-api-openapi.yml
- filename: identik-me-documents-api-openapi.yml
  format: yaml
  label: identik-me Documents API
  slug: identik-me-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-documents-api-openapi.yml
- filename: identik-me-embedding-api-openapi.yml
  format: yaml
  label: identik-me Embedding API
  slug: identik-me-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-embedding-api-openapi.yml
- filename: identik-me-envelope-api-openapi.yml
  format: yaml
  label: identik-me Envelope API
  slug: identik-me-envelope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-envelope-api-openapi.yml
- filename: identik-me-envelope-attachments-api-openapi.yml
  format: yaml
  label: identik-me Envelope Attachments API
  slug: identik-me-envelope-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-envelope-attachments-api-openapi.yml
- filename: identik-me-envelope-fields-api-openapi.yml
  format: yaml
  label: identik-me Envelope Fields API
  slug: identik-me-envelope-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-envelope-fields-api-openapi.yml
- filename: identik-me-envelope-items-api-openapi.yml
  format: yaml
  label: identik-me Envelope Items API
  slug: identik-me-envelope-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-envelope-items-api-openapi.yml
- filename: identik-me-envelope-recipients-api-openapi.yml
  format: yaml
  label: identik-me Envelope Recipients API
  slug: identik-me-envelope-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-envelope-recipients-api-openapi.yml
- filename: identik-me-firma-masiva-api-openapi.yml
  format: yaml
  label: identik-me Firma masiva API
  slug: identik-me-firma-masiva-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-firma-masiva-api-openapi.yml
- filename: identik-me-folder-api-openapi.yml
  format: yaml
  label: identik-me Folder API
  slug: identik-me-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-folder-api-openapi.yml
- filename: identik-me-representation-api-openapi.yml
  format: yaml
  label: identik-me Representation API
  slug: identik-me-representation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-representation-api-openapi.yml
- filename: identik-me-template-api-openapi.yml
  format: yaml
  label: identik-me Template API
  slug: identik-me-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-template-api-openapi.yml
- filename: identik-me-template-fields-api-openapi.yml
  format: yaml
  label: identik-me Template Fields API
  slug: identik-me-template-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-template-fields-api-openapi.yml
- filename: identik-me-template-recipients-api-openapi.yml
  format: yaml
  label: identik-me Template Recipients API
  slug: identik-me-template-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-template-recipients-api-openapi.yml
- filename: identik-me-templates-api-openapi.yml
  format: yaml
  label: identik-me Templates API
  slug: identik-me-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identik-me/openapi/identik-me-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: identik.me
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 24 18:41:04 2027 GMT
  host: identik.me
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 24 17:14:54 2027 GMT
  host: firma.identik.me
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
- cert_expires: Feb 24 17:14:54 2027 GMT
  host: electronica.identik.me
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: identik-me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for identik-me, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: identik-me
provider_slug: identik-me
slug: identik-me-domain-security
source_filename: identik-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: identik.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 18:41:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: firma.identik.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:14:54 2027 GMT\n  hsts: null\n- host: electronica.identik.me\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:14:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: identik.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/identik-me/security/identik-me-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Signature
- Document Automation
- Argentina
---
