---
api_specs:
- filename: berrergate-com-a2a-api-openapi.yml
  format: yaml
  label: Berrer A2a API
  slug: berrergate-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-a2a-api-openapi.yml
- filename: berrergate-com-agent-api-openapi.yml
  format: yaml
  label: Berrer Agent API
  slug: berrergate-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-agent-api-openapi.yml
- filename: berrergate-com-research-api-openapi.yml
  format: yaml
  label: Berrer Research API
  slug: berrergate-com-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-research-api-openapi.yml
- filename: berrergate-com-search-api-openapi.yml
  format: yaml
  label: Berrer Search API
  slug: berrergate-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-search-api-openapi.yml
- filename: berrergate-com-skill-md-api-openapi.yml
  format: yaml
  label: Berrer Skill.md API
  slug: berrergate-com-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-skill-md-api-openapi.yml
- filename: berrergate-com-well-known-api-openapi.yml
  format: yaml
  label: Berrer .well Known API
  slug: berrergate-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/berrergate-com/openapi/berrergate-com-well-known-api-openapi.yml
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
  domain: berrergate.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: a2a-registry.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 18:05:26 2027 GMT
  host: berrergate.com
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
- cert_expires: Jan 17 21:25:06 2027 GMT
  host: api.berrergate.com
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
- cert_expires: Feb 11 09:37:34 2027 GMT
  host: www.a2a-registry.org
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Berrer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Berrer, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Berrer
provider_slug: berrergate-com
slug: berrergate-com-domain-security
source_filename: berrergate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: berrergate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:05:26 2027 GMT\n  hsts: false\n- host: api.berrergate.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 21:25:06 2027 GMT\n  hsts: null\n- host: www.a2a-registry.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:37:34 2027 GMT\n  hsts: false\ndomains:\n- domain: berrergate.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: a2a-registry.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/berrergate-com/security/berrergate-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agents
- Agentic Commerce
- A2A
- MCP
- x402
- Procurement
- Tool Discovery
- API Discovery
- Inference
- Research
- Agent-Native
---
