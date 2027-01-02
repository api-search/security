---
api_specs:
- filename: zinvyl-com-agent-machine-payment-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Machine Payment API
  slug: zinvyl-com-agent-machine-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-machine-payment-api-openapi.yml
- filename: zinvyl-com-agent-payment-route-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Payment Route API
  slug: zinvyl-com-agent-payment-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-payment-route-api-openapi.yml
- filename: zinvyl-com-network-api-openapi.yml
  format: yaml
  label: Zinvyl Network API
  slug: zinvyl-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-network-api-openapi.yml
- filename: zinvyl-com-order-acceptance-api-openapi.yml
  format: yaml
  label: Zinvyl Order Acceptance API
  slug: zinvyl-com-order-acceptance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-acceptance-api-openapi.yml
- filename: zinvyl-com-order-file-api-openapi.yml
  format: yaml
  label: Zinvyl Order File API
  slug: zinvyl-com-order-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-file-api-openapi.yml
- filename: zinvyl-com-order-files-api-openapi.yml
  format: yaml
  label: Zinvyl Order Files API
  slug: zinvyl-com-order-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-files-api-openapi.yml
- filename: zinvyl-com-order-status-api-openapi.yml
  format: yaml
  label: Zinvyl Order Status API
  slug: zinvyl-com-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-status-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: zinvyl.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 19 09:54:30 2027 GMT
  host: zinvyl.com
  hsts: true
  hsts_max_age: 5184000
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
name: Zinvyl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zinvyl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Zinvyl
provider_slug: zinvyl-com
slug: zinvyl-com-domain-security
source_filename: zinvyl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zinvyl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:54:30 2027 GMT\n  hsts: true\n  hsts_max_age: 5184000\ndomains:\n- domain: zinvyl.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zinvyl-com/security/zinvyl-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Venture Building
- Business Systems
- Marketplace
- Workflows
- Innovation
---
