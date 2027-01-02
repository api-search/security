---
api_specs:
- filename: frontmcp-dev-auth-openapi-generated.yml
  format: yaml
  label: FrontMCP Authentication overview API
  slug: auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontmcp-dev/openapi/_ae-authored/frontmcp-dev-auth-openapi-generated.yml
- filename: frontmcp-dev-core-openapi-generated.yml
  format: yaml
  label: FrontMCP core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontmcp-dev/openapi/_ae-authored/frontmcp-dev-core-openapi-generated.yml
- filename: frontmcp-dev-sdk-openapi-generated.yml
  format: yaml
  label: FrontMCP SDK overview API
  slug: sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frontmcp-dev/openapi/_ae-authored/frontmcp-dev-sdk-openapi-generated.yml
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
  domain: frontmcp.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: auth0.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Feb  9 08:19:50 2027 GMT
  host: frontmcp.dev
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
- cert_expires: Feb 10 19:41:09 2027 GMT
  host: acme.eu.auth0.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FrontMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FrontMCP, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: FrontMCP
provider_slug: frontmcp-dev
slug: frontmcp-dev-domain-security
source_filename: frontmcp-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: frontmcp.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:19:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: acme.eu.auth0.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:41:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: frontmcp.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: auth0.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - adobe\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/frontmcp-dev/security/frontmcp-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- TypeScript
- Framework
- Open Source
- MCP
---
