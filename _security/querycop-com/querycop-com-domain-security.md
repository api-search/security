---
api_specs:
- filename: querycop-com-arena-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Arena API
  slug: querycop-com-arena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-arena-api-openapi.yml
- filename: querycop-com-health-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Health API
  slug: querycop-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-health-api-openapi.yml
- filename: querycop-com-leaderboard-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Leaderboard API
  slug: querycop-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-leaderboard-api-openapi.yml
- filename: querycop-com-practice-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Practice API
  slug: querycop-com-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-practice-api-openapi.yml
- filename: querycop-com-review-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Review API
  slug: querycop-com-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-review-api-openapi.yml
- filename: querycop-com-review-batch-api-openapi.yml
  format: yaml
  label: Japan Business & Legal Intel MCP Review Batch API
  slug: querycop-com-review-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/querycop-com/openapi/querycop-com-review-batch-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: querycop.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 19:16:55 2027 GMT
  host: querycop.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Japan Business & Legal Intel MCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Japan Business & Legal Intel MCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Japan Business & Legal Intel MCP
provider_slug: querycop-com
slug: querycop-com-domain-security
source_filename: querycop-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: querycop.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 19:16:55 2027 GMT\n  hsts: false\ndomains:\n- domain: querycop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/querycop-com/security/querycop-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
