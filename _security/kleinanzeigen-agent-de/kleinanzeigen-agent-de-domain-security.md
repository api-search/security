---
api_specs:
- filename: kleinanzeigen-agent-de-ads-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Ads API
  slug: kleinanzeigen-agent-de-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-ads-api-openapi.yml
- filename: kleinanzeigen-agent-de-categories-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Categories API
  slug: kleinanzeigen-agent-de-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-categories-api-openapi.yml
- filename: kleinanzeigen-agent-de-history-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de History API
  slug: kleinanzeigen-agent-de-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-history-api-openapi.yml
- filename: kleinanzeigen-agent-de-locations-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Locations API
  slug: kleinanzeigen-agent-de-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-locations-api-openapi.yml
- filename: kleinanzeigen-agent-de-search-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Search API
  slug: kleinanzeigen-agent-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-search-api-openapi.yml
- filename: kleinanzeigen-agent-de-sellers-api-openapi.yml
  format: yaml
  label: kleinanzeigen-agent-de Sellers API
  slug: kleinanzeigen-agent-de-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kleinanzeigen-agent-de/openapi/kleinanzeigen-agent-de-sellers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: kleinanzeigen-agent.de
    published: true
  dnssec: true
  dnssec_validated: true
  domain: kleinanzeigen-agent.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 00:25:19 2027 GMT
  host: kleinanzeigen-agent.de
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
- cert_expires: Feb  6 00:25:19 2027 GMT
  host: api.kleinanzeigen-agent.de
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
name: kleinanzeigen-agent-de Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kleinanzeigen-agent-de, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: kleinanzeigen-agent-de
provider_slug: kleinanzeigen-agent-de
slug: kleinanzeigen-agent-de-domain-security
source_filename: kleinanzeigen-agent-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kleinanzeigen-agent.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:25:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.kleinanzeigen-agent.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 00:25:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kleinanzeigen-agent.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: kleinanzeigen-agent.de\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/kleinanzeigen-agent-de/security/kleinanzeigen-agent-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Search
- Monitoring
- Market Analysis
- Germany
- Kleinanzeigen
---
