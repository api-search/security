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
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dnssec: false
  domain: wetransform.com
  spf: true
hosts:
- cert_expires: Dec 13 23:59:59 2026 GMT
  host: wetransform.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WeTransform Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WeTransform, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: WeTransform
provider_slug: wetransform
slug: wetransform-domain-security
source_filename: wetransform-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wetransform.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 13 23:59:59 2026 GMT\n  hsts: false\ndomains:\n- domain: wetransform.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n"
source_yaml_url: https://artifacts.apis.io/wetransform/security/wetransform-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data Integration
- B2B SaaS
- No-Code
- Artificial Intelligence
- Embedded Import
---
