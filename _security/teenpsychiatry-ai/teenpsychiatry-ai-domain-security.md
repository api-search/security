---
api_specs:
- filename: teenpsychiatry-ai-articles-api-openapi.yml
  format: yaml
  label: Psychiatry for Teens Articles API
  slug: teenpsychiatry-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teenpsychiatry-ai/openapi/teenpsychiatry-ai-articles-api-openapi.yml
- filename: teenpsychiatry-ai-mcp-api-openapi.yml
  format: yaml
  label: Psychiatry for Teens MCP API
  slug: teenpsychiatry-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teenpsychiatry-ai/openapi/teenpsychiatry-ai-mcp-api-openapi.yml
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
  domain: teenpsychiatry.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 05:06:29 2027 GMT
  host: teenpsychiatry.ai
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
name: Psychiatry for Teens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Psychiatry for Teens, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Psychiatry for Teens
provider_slug: teenpsychiatry-ai
slug: teenpsychiatry-ai-domain-security
source_filename: teenpsychiatry-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teenpsychiatry.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 05:06:29 2027 GMT\n  hsts: false\ndomains:\n- domain: teenpsychiatry.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teenpsychiatry-ai/security/teenpsychiatry-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- Psychiatry
- Adolescents
- Clinical Tools
- Open Access
---
