---
api_specs:
- filename: connectmeguru-com-agentic-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Agentic API
  slug: connectmeguru-com-agentic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-agentic-api-openapi.yml
- filename: connectmeguru-com-discount-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Discount API
  slug: connectmeguru-com-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-discount-api-openapi.yml
- filename: connectmeguru-com-products-api-openapi.yml
  format: yaml
  label: ConnectMeGuru Products API
  slug: connectmeguru-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectmeguru-com/openapi/connectmeguru-com-products-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: connectmeguru.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 26 06:17:11 2027 GMT
  host: www.connectmeguru.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 02:53:50 2027 GMT
  host: partner.connectmeguru.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ConnectMeGuru Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ConnectMeGuru, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ConnectMeGuru
provider_slug: connectmeguru-com
slug: connectmeguru-com-domain-security
source_filename: connectmeguru-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.connectmeguru.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 06:17:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partner.connectmeguru.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 02:53:50 2027 GMT\n  hsts: false\ndomains:\n- domain: connectmeguru.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/connectmeguru-com/security/connectmeguru-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- eSIM
- Travel
- Telecommunications
- Mobile Data
- Connectivity
- Wholesale
- MCP
- AI Agents
---
