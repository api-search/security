---
api_specs:
- filename: salt19-com-agent-api-openapi.yml
  format: yaml
  label: SALT19 Agent API
  slug: salt19-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-agent-api-openapi.yml
- filename: salt19-com-ai-api-openapi.yml
  format: yaml
  label: SALT19 AI API
  slug: salt19-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-ai-api-openapi.yml
- filename: salt19-com-developer-tools-api-openapi.yml
  format: yaml
  label: SALT19 Developer Tools API
  slug: salt19-com-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-developer-tools-api-openapi.yml
- filename: salt19-com-discovery-api-openapi.yml
  format: yaml
  label: SALT19 Discovery API
  slug: salt19-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-discovery-api-openapi.yml
- filename: salt19-com-fresh-state-api-openapi.yml
  format: yaml
  label: SALT19 Fresh State API
  slug: salt19-com-fresh-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-fresh-state-api-openapi.yml
- filename: salt19-com-github-api-openapi.yml
  format: yaml
  label: SALT19 GitHub API
  slug: salt19-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-github-api-openapi.yml
- filename: salt19-com-http-api-openapi.yml
  format: yaml
  label: SALT19 HTTP API
  slug: salt19-com-http-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-http-api-openapi.yml
- filename: salt19-com-npm-api-openapi.yml
  format: yaml
  label: SALT19 Npm API
  slug: salt19-com-npm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-npm-api-openapi.yml
- filename: salt19-com-proof402-api-openapi.yml
  format: yaml
  label: SALT19 Proof402 API
  slug: salt19-com-proof402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salt19-com/openapi/salt19-com-proof402-api-openapi.yml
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
  domain: salt19.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 02:54:08 2027 GMT
  host: salt19.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Jan 19 01:17:28 2027 GMT
  host: api.salt19.com
  hsts: null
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
name: SALT19 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SALT19, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SALT19
provider_slug: salt19-com
slug: salt19-com-domain-security
source_filename: salt19-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: salt19.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:54:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.salt19.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 01:17:28 2027 GMT\n  hsts: null\ndomains:\n- domain: salt19.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/salt19-com/security/salt19-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Autonomous Systems
- Governance
- Verification
- Research
---
