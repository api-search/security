---
api_specs:
- filename: trusgent-com-agent-preview-api-openapi.yml
  format: yaml
  label: Trusgent Agent Preview API
  slug: trusgent-com-agent-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-agent-preview-api-openapi.yml
- filename: trusgent-com-agents-api-openapi.yml
  format: yaml
  label: Trusgent Agents API
  slug: trusgent-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-agents-api-openapi.yml
- filename: trusgent-com-b-api-openapi.yml
  format: yaml
  label: Trusgent B API
  slug: trusgent-com-b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-b-api-openapi.yml
- filename: trusgent-com-companies-registry-api-openapi.yml
  format: yaml
  label: Trusgent Companies Registry API
  slug: trusgent-com-companies-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-companies-registry-api-openapi.yml
- filename: trusgent-com-rankings-api-openapi.yml
  format: yaml
  label: Trusgent Rankings API
  slug: trusgent-com-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-rankings-api-openapi.yml
- filename: trusgent-com-registry-api-openapi.yml
  format: yaml
  label: Trusgent Registry API
  slug: trusgent-com-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-registry-api-openapi.yml
- filename: trusgent-com-search-api-openapi.yml
  format: yaml
  label: Trusgent Search API
  slug: trusgent-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-search-api-openapi.yml
- filename: trusgent-com-t-api-openapi.yml
  format: yaml
  label: Trusgent T API
  slug: trusgent-com-t-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-t-api-openapi.yml
- filename: trusgent-com-verify-api-openapi.yml
  format: yaml
  label: Trusgent Verify API
  slug: trusgent-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trusgent-com/openapi/trusgent-com-verify-api-openapi.yml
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
  domain: trusgent.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 07:50:16 2027 GMT
  host: www.trusgent.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trusgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trusgent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Trusgent
provider_slug: trusgent-com
slug: trusgent-com-domain-security
source_filename: trusgent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trusgent.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:50:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trusgent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trusgent-com/security/trusgent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity
- TrustLayer
- AI verification
- Agent Infrastructure
- OpenAPI
- portable identifier
---
