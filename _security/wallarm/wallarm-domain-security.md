---
api_specs:
- filename: wallarm-applications-api-openapi.yml
  format: yaml
  label: Wallarm Applications API
  slug: wallarm-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-applications-api-openapi.yml
- filename: wallarm-attacks-api-openapi.yml
  format: yaml
  label: Wallarm Attacks API
  slug: wallarm-attacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-attacks-api-openapi.yml
- filename: wallarm-integrations-api-openapi.yml
  format: yaml
  label: Wallarm Integrations API
  slug: wallarm-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-integrations-api-openapi.yml
- filename: wallarm-ip-lists-api-openapi.yml
  format: yaml
  label: Wallarm IP Lists API
  slug: wallarm-ip-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-ip-lists-api-openapi.yml
- filename: wallarm-nodes-api-openapi.yml
  format: yaml
  label: Wallarm Nodes API
  slug: wallarm-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-nodes-api-openapi.yml
- filename: wallarm-rules-api-openapi.yml
  format: yaml
  label: Wallarm Rules API
  slug: wallarm-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-rules-api-openapi.yml
- filename: wallarm-triggers-api-openapi.yml
  format: yaml
  label: Wallarm Triggers API
  slug: wallarm-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-triggers-api-openapi.yml
- filename: wallarm-user-api-openapi.yml
  format: yaml
  label: Wallarm User API
  slug: wallarm-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-user-api-openapi.yml
- filename: wallarm-vulnerabilities-api-openapi.yml
  format: yaml
  label: Wallarm Vulnerabilities API
  slug: wallarm-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wallarm/openapi/wallarm-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wallarm.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb  9 00:03:17 2027 GMT
  host: www.wallarm.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 23 19:34:31 2027 GMT
  host: docs.wallarm.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 17:09:40 2027 GMT
  host: us1.api.wallarm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wallarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wallarm, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wallarm
provider_slug: wallarm
slug: wallarm-domain-security
source_filename: wallarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wallarm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:03:17 2027 GMT\n  hsts: null\n- host: docs.wallarm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 19:34:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us1.api.wallarm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:09:40 2027 GMT\n  hsts: null\ndomains:\n- domain: wallarm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wallarm/security/wallarm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- API Security
- Security Testing
- WAF
- Cybersecurity
---
