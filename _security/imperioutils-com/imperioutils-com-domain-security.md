---
api_specs:
- filename: imperioutils-com-demo-pubblica-api-openapi.yml
  format: yaml
  label: Imperio Demo pubblica API
  slug: imperioutils-com-demo-pubblica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-demo-pubblica-api-openapi.yml
- filename: imperioutils-com-health-api-openapi.yml
  format: yaml
  label: Imperio Health API
  slug: imperioutils-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-health-api-openapi.yml
- filename: imperioutils-com-mcp-api-openapi.yml
  format: yaml
  label: Imperio MCP API
  slug: imperioutils-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-mcp-api-openapi.yml
- filename: imperioutils-com-registry-api-openapi.yml
  format: yaml
  label: Imperio Registry API
  slug: imperioutils-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-registry-api-openapi.yml
- filename: imperioutils-com-tool-api-openapi.yml
  format: yaml
  label: Imperio Tool API
  slug: imperioutils-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-tool-api-openapi.yml
- filename: imperioutils-com-webhookcapture-api-openapi.yml
  format: yaml
  label: Imperio Webhook Capture API
  slug: imperioutils-com-webhookcapture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imperioutils-com/openapi/imperioutils-com-webhookcapture-api-openapi.yml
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
  domain: imperioutils.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 12:30:50 2027 GMT
  host: imperioutils.com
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
name: Imperio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imperio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Imperio
provider_slug: imperioutils-com
slug: imperioutils-com-domain-security
source_filename: imperioutils-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imperioutils.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 12:30:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: imperioutils.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imperioutils-com/security/imperioutils-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Tax
- Fraud Prevention
- Italy
---
