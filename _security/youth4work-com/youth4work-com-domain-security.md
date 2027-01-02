---
api_specs:
- filename: youth4work-com-employer-api-openapi.yml
  format: yaml
  label: Youth4work Employer API
  slug: youth4work-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-employer-api-openapi.yml
- filename: youth4work-com-public-api-openapi.yml
  format: yaml
  label: Youth4work Public API
  slug: youth4work-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-public-api-openapi.yml
- filename: youth4work-com-seeker-api-openapi.yml
  format: yaml
  label: Youth4work Seeker API
  slug: youth4work-com-seeker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-seeker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-24'
    index:
    - alpn:
      - h2
      - h3
      target: mcp.youth4work.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: youth4work.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 09:39:24 2027 GMT
  host: www.youth4work.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Youth4work Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Youth4work, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Youth4work
provider_slug: youth4work-com
slug: youth4work-com-domain-security
source_filename: youth4work-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.youth4work.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:39:24 2027 GMT\n  hsts: null\ndomains:\n- domain: youth4work.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: true\n    index:\n    - target: mcp.youth4work.com\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/youth4work-com/security/youth4work-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Careers
- Job
- Recruiting
- Skills Assessment
- Talent
- Education
- India
- MCP
- AI Agents
---
