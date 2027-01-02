---
api_specs:
- filename: vapagent-com-a2a-protocol-api-openapi.yml
  format: yaml
  label: VAP AI A2A Protocol API
  slug: vapagent-com-a2a-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-a2a-protocol-api-openapi.yml
- filename: vapagent-com-agents-api-openapi.yml
  format: yaml
  label: VAP AI Agents API
  slug: vapagent-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-agents-api-openapi.yml
- filename: vapagent-com-authentication-api-openapi.yml
  format: yaml
  label: VAP AI Authentication API
  slug: vapagent-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-authentication-api-openapi.yml
- filename: vapagent-com-deposits-api-openapi.yml
  format: yaml
  label: VAP AI Deposits API
  slug: vapagent-com-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-deposits-api-openapi.yml
- filename: vapagent-com-files-api-openapi.yml
  format: yaml
  label: VAP AI Files API
  slug: vapagent-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-files-api-openapi.yml
- filename: vapagent-com-nsfw-child-backend-api-openapi.yml
  format: yaml
  label: VAP AI NSFW Child Backend API
  slug: vapagent-com-nsfw-child-backend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-nsfw-child-backend-api-openapi.yml
- filename: vapagent-com-operations-api-openapi.yml
  format: yaml
  label: VAP AI Operations API
  slug: vapagent-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-operations-api-openapi.yml
- filename: vapagent-com-tasks-api-openapi.yml
  format: yaml
  label: VAP AI Tasks API
  slug: vapagent-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-tasks-api-openapi.yml
- filename: vapagent-com-trial-api-openapi.yml
  format: yaml
  label: VAP AI Trial API
  slug: vapagent-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-trial-api-openapi.yml
- filename: vapagent-com-vap-api-api-openapi.yml
  format: yaml
  label: VAP AI VAP API
  slug: vapagent-com-vap-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-api-api-openapi.yml
- filename: vapagent-com-vap-code-api-openapi.yml
  format: yaml
  label: VAP AI VAP Code API
  slug: vapagent-com-vap-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-code-api-openapi.yml
- filename: vapagent-com-vap-human-api-openapi.yml
  format: yaml
  label: VAP AI VAP Human API
  slug: vapagent-com-vap-human-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-human-api-openapi.yml
- filename: vapagent-com-vap-room-api-openapi.yml
  format: yaml
  label: VAP AI VAP Room API
  slug: vapagent-com-vap-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-room-api-openapi.yml
- filename: vapagent-com-vap-support-api-openapi.yml
  format: yaml
  label: VAP AI VAP Support API
  slug: vapagent-com-vap-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vapagent-com/openapi/vapagent-com-vap-support-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vapagent.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 16:03:45 2027 GMT
  host: vapagent.com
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
- cert_expires: Feb 19 16:03:45 2027 GMT
  host: api.vapagent.com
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
name: VAP AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VAP AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: VAP AI
provider_slug: vapagent-com
slug: vapagent-com-domain-security
source_filename: vapagent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vapagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:03:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vapagent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:03:45 2027 GMT\n  hsts: null\ndomains:\n- domain: vapagent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vapagent-com/security/vapagent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Platform
- Media Generation
- Code Generation
- Developer Tools
---
