---
api_specs:
- filename: adobe-illustrator-application-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Application API
  slug: adobe-illustrator-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-application-api-openapi.yml
- filename: adobe-illustrator-artboards-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Artboards API
  slug: adobe-illustrator-artboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-artboards-api-openapi.yml
- filename: adobe-illustrator-documents-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Documents API
  slug: adobe-illustrator-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-documents-api-openapi.yml
- filename: adobe-illustrator-graphic-styles-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Graphic Styles API
  slug: adobe-illustrator-graphic-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-graphic-styles-api-openapi.yml
- filename: adobe-illustrator-layers-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Layers API
  slug: adobe-illustrator-layers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-layers-api-openapi.yml
- filename: adobe-illustrator-path-items-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Path Items API
  slug: adobe-illustrator-path-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-path-items-api-openapi.yml
- filename: adobe-illustrator-swatches-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Swatches API
  slug: adobe-illustrator-swatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-swatches-api-openapi.yml
- filename: adobe-illustrator-symbols-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Symbols API
  slug: adobe-illustrator-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-symbols-api-openapi.yml
- filename: adobe-illustrator-text-frames-api-openapi.yml
  format: yaml
  label: Adobe Illustrator Text Frames API
  slug: adobe-illustrator-text-frames-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adobe-illustrator/openapi/adobe-illustrator-text-frames-api-openapi.yml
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
  domain: adobe.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - facebook
  - github
  - google
  - miro
  - openai
  - postman
  - stripe
hosts:
- cert_expires: May 23 23:59:59 2027 GMT
  host: www.adobe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 28 23:59:59 2027 GMT
  host: developer.adobe.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Adobe Illustrator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Adobe Illustrator, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Adobe Illustrator
provider_slug: adobe-illustrator
slug: adobe-illustrator-domain-security
source_filename: adobe-illustrator-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 23 23:59:59 2027 GMT\n  hsts: null\n- host: developer.adobe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: adobe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - facebook\n  - github\n  - google\n  - miro\n  - openai\n  - postman\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adobe-illustrator/security/adobe-illustrator-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Creative Cloud
- Design
- Illustrator
- Vector Graphics
---
