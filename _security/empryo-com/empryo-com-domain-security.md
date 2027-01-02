---
api_specs:
- filename: empryo-com-blog-api-openapi.yml
  format: yaml
  label: Empryo Blog API
  slug: empryo-com-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-blog-api-openapi.yml
- filename: empryo-com-docs-api-openapi.yml
  format: yaml
  label: Empryo Docs API
  slug: empryo-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-docs-api-openapi.yml
- filename: empryo-com-glossary-api-openapi.yml
  format: yaml
  label: Empryo Glossary API
  slug: empryo-com-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-glossary-api-openapi.yml
- filename: empryo-com-health-api-openapi.yml
  format: yaml
  label: Empryo Health API
  slug: empryo-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-health-api-openapi.yml
- filename: empryo-com-latest-json-api-openapi.yml
  format: yaml
  label: Empryo Latest.json API
  slug: empryo-com-latest-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-latest-json-api-openapi.yml
- filename: empryo-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: Empryo Llms Full.txt API
  slug: empryo-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-llms-full-txt-api-openapi.yml
- filename: empryo-com-llms-txt-api-openapi.yml
  format: yaml
  label: Empryo Llms.txt API
  slug: empryo-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-llms-txt-api-openapi.yml
- filename: empryo-com-manifest-api-openapi.yml
  format: yaml
  label: Empryo Manifest API
  slug: empryo-com-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-manifest-api-openapi.yml
- filename: empryo-com-morphs-api-openapi.yml
  format: yaml
  label: Empryo Morphs API
  slug: empryo-com-morphs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-morphs-api-openapi.yml
- filename: empryo-com-morphs-schema-json-api-openapi.yml
  format: yaml
  label: Empryo Morphs.schema.json API
  slug: empryo-com-morphs-schema-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-morphs-schema-json-api-openapi.yml
- filename: empryo-com-releases-api-openapi.yml
  format: yaml
  label: Empryo Releases API
  slug: empryo-com-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-releases-api-openapi.yml
- filename: empryo-com-version-api-openapi.yml
  format: yaml
  label: Empryo Version API
  slug: empryo-com-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empryo-com/openapi/empryo-com-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: empryo.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: empryo.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 00:48:39 2027 GMT
  host: empryo.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Empryo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Empryo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Empryo
provider_slug: empryo-com
slug: empryo-com-domain-security
source_filename: empryo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: empryo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:48:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: empryo.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: empryo.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/empryo-com/security/empryo-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Artificial Intelligence
- Coding
- Automation
- Developer Tools
- Open Source
- Company
---
