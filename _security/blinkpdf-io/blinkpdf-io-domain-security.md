---
api_specs:
- filename: blinkpdf-io-account-api-openapi.yml
  format: yaml
  label: blinkpdf-io Account API
  slug: blinkpdf-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-account-api-openapi.yml
- filename: blinkpdf-io-compose-api-openapi.yml
  format: yaml
  label: blinkpdf-io Compose API
  slug: blinkpdf-io-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-compose-api-openapi.yml
- filename: blinkpdf-io-discovery-api-openapi.yml
  format: yaml
  label: blinkpdf-io Discovery API
  slug: blinkpdf-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-discovery-api-openapi.yml
- filename: blinkpdf-io-docs-api-openapi.yml
  format: yaml
  label: blinkpdf-io Docs API
  slug: blinkpdf-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-docs-api-openapi.yml
- filename: blinkpdf-io-fill-api-openapi.yml
  format: yaml
  label: blinkpdf-io Fill API
  slug: blinkpdf-io-fill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-fill-api-openapi.yml
- filename: blinkpdf-io-fonts-api-openapi.yml
  format: yaml
  label: blinkpdf-io Fonts API
  slug: blinkpdf-io-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-fonts-api-openapi.yml
- filename: blinkpdf-io-health-api-openapi.yml
  format: yaml
  label: blinkpdf-io Health API
  slug: blinkpdf-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-health-api-openapi.yml
- filename: blinkpdf-io-layoutdocument-api-openapi.yml
  format: yaml
  label: blinkpdf-io Layout Document API
  slug: blinkpdf-io-layoutdocument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-layoutdocument-api-openapi.yml
- filename: blinkpdf-io-pages-api-openapi.yml
  format: yaml
  label: blinkpdf-io Pages API
  slug: blinkpdf-io-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-pages-api-openapi.yml
- filename: blinkpdf-io-read-api-openapi.yml
  format: yaml
  label: blinkpdf-io Read API
  slug: blinkpdf-io-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-read-api-openapi.yml
- filename: blinkpdf-io-render-api-openapi.yml
  format: yaml
  label: blinkpdf-io Render API
  slug: blinkpdf-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-render-api-openapi.yml
- filename: blinkpdf-io-sandwichdocument-api-openapi.yml
  format: yaml
  label: blinkpdf-io Sandwich Document API
  slug: blinkpdf-io-sandwichdocument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-sandwichdocument-api-openapi.yml
- filename: blinkpdf-io-stamp-api-openapi.yml
  format: yaml
  label: blinkpdf-io Stamp API
  slug: blinkpdf-io-stamp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-stamp-api-openapi.yml
- filename: blinkpdf-io-templates-api-openapi.yml
  format: yaml
  label: blinkpdf-io Templates API
  slug: blinkpdf-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blinkpdf-io/openapi/blinkpdf-io-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: blinkpdf.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 09:31:47 2027 GMT
  host: blinkpdf.io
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
- cert_expires: Mar 10 20:44:24 2027 GMT
  host: docs.blinkpdf.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 20 06:39:06 2027 GMT
  host: api.blinkpdf.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: blinkpdf-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for blinkpdf-io, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: blinkpdf-io
provider_slug: blinkpdf-io
slug: blinkpdf-io-domain-security
source_filename: blinkpdf-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blinkpdf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 09:31:47 2027 GMT\n  hsts: false\n- host: docs.blinkpdf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 20:44:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.blinkpdf.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:39:06 2027 GMT\n  hsts: false\ndomains:\n- domain: blinkpdf.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n\
  \  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blinkpdf-io/security/blinkpdf-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Document Processing
- Software-as-a-Service
- Automation
---
