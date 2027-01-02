---
api_specs:
- filename: realworldapis-com-ai-recommend-api-openapi.yml
  format: yaml
  label: realworldapis-com Ai Recommend API
  slug: realworldapis-com-ai-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-ai-recommend-api-openapi.yml
- filename: realworldapis-com-apis-api-openapi.yml
  format: yaml
  label: realworldapis-com APIs API
  slug: realworldapis-com-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-apis-api-openapi.yml
- filename: realworldapis-com-capabilities-json-api-openapi.yml
  format: yaml
  label: realworldapis-com Capabilities.json API
  slug: realworldapis-com-capabilities-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-capabilities-json-api-openapi.yml
- filename: realworldapis-com-catalog-json-api-openapi.yml
  format: yaml
  label: realworldapis-com Catalog.json API
  slug: realworldapis-com-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-catalog-json-api-openapi.yml
- filename: realworldapis-com-categories-json-api-openapi.yml
  format: yaml
  label: realworldapis-com Categories.json API
  slug: realworldapis-com-categories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-categories-json-api-openapi.yml
- filename: realworldapis-com-recommend-api-openapi.yml
  format: yaml
  label: realworldapis-com Recommend API
  slug: realworldapis-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-recommend-api-openapi.yml
- filename: realworldapis-com-research-api-openapi.yml
  format: yaml
  label: realworldapis-com Research API
  slug: realworldapis-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-research-api-openapi.yml
- filename: realworldapis-com-verify-requirement-api-openapi.yml
  format: yaml
  label: realworldapis-com Verify Requirement API
  slug: realworldapis-com-verify-requirement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realworldapis-com/openapi/realworldapis-com-verify-requirement-api-openapi.yml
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
  domain: realworldapis.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 06:16:30 2027 GMT
  host: realworldapis.com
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
- cert_expires: Feb 20 16:48:41 2027 GMT
  host: mcp.realworldapis.com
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
name: realworldapis-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for realworldapis-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: realworldapis-com
provider_slug: realworldapis-com
slug: realworldapis-com-domain-security
source_filename: realworldapis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realworldapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 06:16:30 2027 GMT\n  hsts: false\n- host: mcp.realworldapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 16:48:41 2027 GMT\n  hsts: false\ndomains:\n- domain: realworldapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realworldapis-com/security/realworldapis-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Discovery
- Artificial Intelligence
- Physical-World
- RealWorldAPIs
---
