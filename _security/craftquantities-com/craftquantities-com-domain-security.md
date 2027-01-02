---
api_specs:
- filename: craftquantities-com-agent-tools-api-openapi.yml
  format: yaml
  label: Craft Quantities Agent tools API
  slug: craftquantities-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-agent-tools-api-openapi.yml
- filename: craftquantities-com-benchmark-api-openapi.yml
  format: yaml
  label: Craft Quantities Benchmark API
  slug: craftquantities-com-benchmark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-benchmark-api-openapi.yml
- filename: craftquantities-com-calculators-api-openapi.yml
  format: yaml
  label: Craft Quantities Calculators API
  slug: craftquantities-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-calculators-api-openapi.yml
- filename: craftquantities-com-cutting-api-openapi.yml
  format: yaml
  label: Craft Quantities Cutting API
  slug: craftquantities-com-cutting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-cutting-api-openapi.yml
- filename: craftquantities-com-diagnoses-and-documents-api-openapi.yml
  format: yaml
  label: Craft Quantities Diagnoses and documents API
  slug: craftquantities-com-diagnoses-and-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-diagnoses-and-documents-api-openapi.yml
- filename: craftquantities-com-discovery-api-openapi.yml
  format: yaml
  label: Craft Quantities Discovery API
  slug: craftquantities-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-discovery-api-openapi.yml
- filename: craftquantities-com-house-and-canvas-api-openapi.yml
  format: yaml
  label: Craft Quantities House and canvas API
  slug: craftquantities-com-house-and-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-house-and-canvas-api-openapi.yml
- filename: craftquantities-com-planner-api-openapi.yml
  format: yaml
  label: Craft Quantities Planner API
  slug: craftquantities-com-planner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-planner-api-openapi.yml
- filename: craftquantities-com-project-files-api-openapi.yml
  format: yaml
  label: Craft Quantities Project files API
  slug: craftquantities-com-project-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-project-files-api-openapi.yml
- filename: craftquantities-com-quotes-api-openapi.yml
  format: yaml
  label: Craft Quantities Quotes API
  slug: craftquantities-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-quotes-api-openapi.yml
- filename: craftquantities-com-solve-backwards-api-openapi.yml
  format: yaml
  label: Craft Quantities Solve backwards API
  slug: craftquantities-com-solve-backwards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-solve-backwards-api-openapi.yml
- filename: craftquantities-com-takeoffs-api-openapi.yml
  format: yaml
  label: Craft Quantities Takeoffs API
  slug: craftquantities-com-takeoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-takeoffs-api-openapi.yml
- filename: craftquantities-com-units-api-openapi.yml
  format: yaml
  label: Craft Quantities Units API
  slug: craftquantities-com-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-units-api-openapi.yml
- filename: craftquantities-com-worked-examples-api-openapi.yml
  format: yaml
  label: Craft Quantities Worked examples API
  slug: craftquantities-com-worked-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftquantities-com/openapi/craftquantities-com-worked-examples-api-openapi.yml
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
  domain: craftquantities.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 17:13:30 2027 GMT
  host: craftquantities.com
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
- cert_expires: Mar  9 17:13:30 2027 GMT
  host: api.craftquantities.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Craft Quantities Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Craft Quantities, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Craft Quantities
provider_slug: craftquantities-com
slug: craftquantities-com-domain-security
source_filename: craftquantities-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craftquantities.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:13:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.craftquantities.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:13:30 2027 GMT\n  hsts: false\ndomains:\n- domain: craftquantities.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craftquantities-com/security/craftquantities-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Construction
- Calculators
- Estimating
- Building Materials
- Open Data
- MCP
---
