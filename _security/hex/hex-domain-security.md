---
api_specs:
- filename: hex-cells-api-openapi.yml
  format: yaml
  label: Hex Cells API
  slug: hex-cells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-cells-api-openapi.yml
- filename: hex-collections-api-openapi.yml
  format: yaml
  label: Hex Collections API
  slug: hex-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-collections-api-openapi.yml
- filename: hex-context-api-openapi.yml
  format: yaml
  label: Hex Context API
  slug: hex-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-context-api-openapi.yml
- filename: hex-data-connections-api-openapi.yml
  format: yaml
  label: Hex Data Connections API
  slug: hex-data-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-data-connections-api-openapi.yml
- filename: hex-embedding-api-openapi.yml
  format: yaml
  label: Hex Embedding API
  slug: hex-embedding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-embedding-api-openapi.yml
- filename: hex-groups-api-openapi.yml
  format: yaml
  label: Hex Groups API
  slug: hex-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-groups-api-openapi.yml
- filename: hex-guides-api-openapi.yml
  format: yaml
  label: Hex Guides API
  slug: hex-guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-guides-api-openapi.yml
- filename: hex-projects-api-openapi.yml
  format: yaml
  label: Hex Projects API
  slug: hex-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-projects-api-openapi.yml
- filename: hex-semantic-projects-models-api-openapi.yml
  format: yaml
  label: Hex Semantic (projects|models) API
  slug: hex-semantic-projects-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-semantic-projects-models-api-openapi.yml
- filename: hex-threads-api-openapi.yml
  format: yaml
  label: Hex Threads API
  slug: hex-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-threads-api-openapi.yml
- filename: hex-users-api-openapi.yml
  format: yaml
  label: Hex Users API
  slug: hex-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-users-api-openapi.yml
- filename: hex-suggestions-api-openapi.yml
  format: yaml
  label: Hex Suggestions API
  slug: hex-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hex/openapi/hex-suggestions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:caa-reports@hex.tech"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hex.tech
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 17 20:23:02 2027 GMT
  host: www.hex.tech
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  4 18:42:11 2027 GMT
  host: learn.hex.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 20:23:02 2027 GMT
  host: app.hex.tech
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Hex
provider_slug: hex
slug: hex-domain-security
source_filename: hex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hex.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: learn.hex.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:42:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.hex.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hex.tech\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:caa-reports@hex.tech\"\n  - 0 issue \"amazon.com\"\
  \n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hex/security/hex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Data Science
- Notebooks
- Business Intelligence
- Data Apps
- Artificial Intelligence
- Agents
- Semantic Layer
- Developer Tools
---
