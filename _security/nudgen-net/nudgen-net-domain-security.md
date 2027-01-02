---
api_specs:
- filename: nudgen-net-ai-api-openapi.yml
  format: yaml
  label: Nudgen AI API
  slug: nudgen-net-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-ai-api-openapi.yml
- filename: nudgen-net-brand-settings-api-openapi.yml
  format: yaml
  label: Nudgen Brand settings API
  slug: nudgen-net-brand-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-brand-settings-api-openapi.yml
- filename: nudgen-net-campaigns-api-openapi.yml
  format: yaml
  label: Nudgen Campaigns API
  slug: nudgen-net-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-campaigns-api-openapi.yml
- filename: nudgen-net-contacts-api-openapi.yml
  format: yaml
  label: Nudgen Contacts API
  slug: nudgen-net-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-contacts-api-openapi.yml
- filename: nudgen-net-identity-api-openapi.yml
  format: yaml
  label: Nudgen Identity API
  slug: nudgen-net-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-identity-api-openapi.yml
- filename: nudgen-net-map-leads-api-openapi.yml
  format: yaml
  label: Nudgen Map Leads API
  slug: nudgen-net-map-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-map-leads-api-openapi.yml
- filename: nudgen-net-sending-domains-api-openapi.yml
  format: yaml
  label: Nudgen Sending domains API
  slug: nudgen-net-sending-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-sending-domains-api-openapi.yml
- filename: nudgen-net-team-api-keys-api-openapi.yml
  format: yaml
  label: Nudgen Team API keys API
  slug: nudgen-net-team-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nudgen-net/openapi/nudgen-net-team-api-keys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: nudgen.net
    published: true
  dnssec: true
  dnssec_validated: true
  domain: nudgen.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - openai
  - stripe
hosts:
- cert_expires: Jan 26 18:49:03 2027 GMT
  host: nudgen.net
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
- cert_expires: Jan 26 18:49:03 2027 GMT
  host: docs.nudgen.net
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
- cert_expires: Jan 26 18:49:03 2027 GMT
  host: app.nudgen.net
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nudgen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nudgen, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nudgen
provider_slug: nudgen-net
slug: nudgen-net-domain-security
source_filename: nudgen-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nudgen.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:49:03 2027 GMT\n  hsts: false\n- host: docs.nudgen.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:49:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.nudgen.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 18:49:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nudgen.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - ahrefs\n  - google\n  - openai\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: nudgen.net\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/nudgen-net/security/nudgen-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Payments
- Identity
- Communications
---
