---
api_specs:
- filename: stackscope-dev-breakdown-api-openapi.yml
  format: yaml
  label: stackscope-dev Breakdown API
  slug: stackscope-dev-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-breakdown-api-openapi.yml
- filename: stackscope-dev-export-api-openapi.yml
  format: yaml
  label: stackscope-dev Export API
  slug: stackscope-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-export-api-openapi.yml
- filename: stackscope-dev-launches-api-openapi.yml
  format: yaml
  label: stackscope-dev Launches API
  slug: stackscope-dev-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-launches-api-openapi.yml
- filename: stackscope-dev-lookup-api-openapi.yml
  format: yaml
  label: stackscope-dev Lookup API
  slug: stackscope-dev-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-lookup-api-openapi.yml
- filename: stackscope-dev-status-api-openapi.yml
  format: yaml
  label: stackscope-dev Status API
  slug: stackscope-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-status-api-openapi.yml
- filename: stackscope-dev-tech-api-openapi.yml
  format: yaml
  label: stackscope-dev Tech API
  slug: stackscope-dev-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-tech-api-openapi.yml
- filename: stackscope-dev-trends-api-openapi.yml
  format: yaml
  label: stackscope-dev Trends API
  slug: stackscope-dev-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-trends-api-openapi.yml
- filename: stackscope-dev-watches-api-openapi.yml
  format: yaml
  label: stackscope-dev Watches API
  slug: stackscope-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-watches-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: mcp.stackscope.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: stackscope.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h3
      - h2
      target: firstsited.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: firstsited.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 10:04:44 2027 GMT
  host: stackscope.dev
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
- cert_expires: Mar 17 14:34:07 2027 GMT
  host: firstsited.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: stackscope-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stackscope-dev, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: stackscope-dev
provider_slug: stackscope-dev
slug: stackscope-dev-domain-security
source_filename: stackscope-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackscope.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:04:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: firstsited.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 14:34:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stackscope.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: mcp.stackscope.dev\n\
  \      alpn:\n      - mcp\n    agents: []\n- domain: firstsited.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: firstsited.com\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/stackscope-dev/security/stackscope-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
