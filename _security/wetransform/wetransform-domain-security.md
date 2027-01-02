---
api_specs:
- filename: wetransform-callback-api-openapi.yml
  format: yaml
  label: WeTransform Callback API
  slug: wetransform-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-callback-api-openapi.yml
- filename: wetransform-en-api-openapi.yml
  format: yaml
  label: WeTransform En API
  slug: wetransform-en-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-en-api-openapi.yml
- filename: wetransform-orders-api-openapi.yml
  format: yaml
  label: WeTransform Orders API
  slug: wetransform-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-orders-api-openapi.yml
- filename: wetransform-power-functions-api-openapi.yml
  format: yaml
  label: WeTransform Power Functions API
  slug: wetransform-power-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-power-functions-api-openapi.yml
- filename: wetransform-products-api-openapi.yml
  format: yaml
  label: WeTransform Products API
  slug: wetransform-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-products-api-openapi.yml
- filename: wetransform-sender-api-openapi.yml
  format: yaml
  label: WeTransform Sender API
  slug: wetransform-sender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-sender-api-openapi.yml
- filename: wetransform-transformation-api-openapi.yml
  format: yaml
  label: WeTransform Transformation API
  slug: wetransform-transformation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wetransform/openapi/wetransform-transformation-api-openapi.yml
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
  domain: wetransform.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 12 23:59:59 2027 GMT
  host: wetransform.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: api.wetransform.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: WeTransform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WeTransform, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WeTransform
provider_slug: wetransform
slug: wetransform-domain-security
source_filename: wetransform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wetransform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:59:59 2027 GMT\n  hsts: false\n- host: api.wetransform.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: wetransform.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wetransform/security/wetransform-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Integration
- B2B SaaS
- No-Code
- Artificial Intelligence
- Embedded Import
---
