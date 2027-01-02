---
api_specs:
- filename: alphasense-authentication-api-openapi.yml
  format: yaml
  label: AlphaSense Authentication API
  slug: alphasense-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphasense/openapi/alphasense-authentication-api-openapi.yml
- filename: alphasense-gensearch-api-openapi.yml
  format: yaml
  label: AlphaSense GenSearch API
  slug: alphasense-gensearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphasense/openapi/alphasense-gensearch-api-openapi.yml
- filename: alphasense-ingestion-api-openapi.yml
  format: yaml
  label: AlphaSense Ingestion API
  slug: alphasense-ingestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphasense/openapi/alphasense-ingestion-api-openapi.yml
- filename: alphasense-search-api-openapi.yml
  format: yaml
  label: AlphaSense Search API
  slug: alphasense-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphasense/openapi/alphasense-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: alpha-sense.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - slack
  - zoom
hosts:
- cert_expires: Feb  7 14:41:31 2027 GMT
  host: www.alpha-sense.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  1 23:59:59 2027 GMT
  host: developer.alpha-sense.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  7 00:14:13 2027 GMT
  host: api.alpha-sense.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AlphaSense Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlphaSense, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: AlphaSense
provider_slug: alphasense
slug: alphasense-domain-security
source_filename: alphasense-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alpha-sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 14:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.alpha-sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.alpha-sense.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 00:14:13 2027 GMT\n  hsts: null\ndomains:\n- domain: alpha-sense.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alphasense/security/alphasense-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Market Intelligence
- Financial Research
- Search
- Generative AI
- AI Agents
- Expert Calls
- Document Intelligence
- Enterprise Intelligence
- MCP
- GraphQL
---
