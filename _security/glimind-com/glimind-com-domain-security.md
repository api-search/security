---
api_specs:
- filename: glimind-com-alternatives-api-openapi.yml
  format: yaml
  label: Glimind Alternatives API
  slug: glimind-com-alternatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-alternatives-api-openapi.yml
- filename: glimind-com-breakages-api-openapi.yml
  format: yaml
  label: Glimind Breakages API
  slug: glimind-com-breakages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-breakages-api-openapi.yml
- filename: glimind-com-health-api-openapi.yml
  format: yaml
  label: Glimind Health API
  slug: glimind-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-health-api-openapi.yml
- filename: glimind-com-ingest-api-openapi.yml
  format: yaml
  label: Glimind Ingest API
  slug: glimind-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-ingest-api-openapi.yml
- filename: glimind-com-keys-api-openapi.yml
  format: yaml
  label: Glimind Keys API
  slug: glimind-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-keys-api-openapi.yml
- filename: glimind-com-ping-api-openapi.yml
  format: yaml
  label: Glimind Ping API
  slug: glimind-com-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-ping-api-openapi.yml
- filename: glimind-com-reliability-api-openapi.yml
  format: yaml
  label: Glimind Reliability API
  slug: glimind-com-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-reliability-api-openapi.yml
- filename: glimind-com-report-api-openapi.yml
  format: yaml
  label: Glimind Report API
  slug: glimind-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-report-api-openapi.yml
- filename: glimind-com-route-api-openapi.yml
  format: yaml
  label: Glimind Route API
  slug: glimind-com-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-route-api-openapi.yml
- filename: glimind-com-score-api-openapi.yml
  format: yaml
  label: Glimind Score API
  slug: glimind-com-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-score-api-openapi.yml
- filename: glimind-com-search-api-openapi.yml
  format: yaml
  label: Glimind Search API
  slug: glimind-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glimind-com/openapi/glimind-com-search-api-openapi.yml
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
  domain: glimind.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 18:47:14 2027 GMT
  host: glimind.com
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
name: Glimind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Glimind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Glimind
provider_slug: glimind-com
slug: glimind-com-domain-security
source_filename: glimind-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: glimind.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 18:47:14 2027 GMT\n  hsts: false\ndomains:\n- domain: glimind.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/glimind-com/security/glimind-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Reliability
- MCP
- Tools
- Platform
---
