---
api_specs:
- filename: blocklottos-com-advertising-api-openapi.yml
  format: yaml
  label: Block Lottos Advertising API
  slug: blocklottos-com-advertising-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocklottos-com/openapi/blocklottos-com-advertising-api-openapi.yml
- filename: blocklottos-com-affiliate-api-openapi.yml
  format: yaml
  label: Block Lottos Affiliate API
  slug: blocklottos-com-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocklottos-com/openapi/blocklottos-com-affiliate-api-openapi.yml
- filename: blocklottos-com-agents-api-openapi.yml
  format: yaml
  label: Block Lottos Agents API
  slug: blocklottos-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocklottos-com/openapi/blocklottos-com-agents-api-openapi.yml
- filename: blocklottos-com-lottery-api-openapi.yml
  format: yaml
  label: Block Lottos Lottery API
  slug: blocklottos-com-lottery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blocklottos-com/openapi/blocklottos-com-lottery-api-openapi.yml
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
  domain: blocklottos.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 07:00:59 2027 GMT
  host: blocklottos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Block Lottos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Block Lottos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Block Lottos
provider_slug: blocklottos-com
slug: blocklottos-com-domain-security
source_filename: blocklottos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blocklottos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 29 07:00:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blocklottos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blocklottos-com/security/blocklottos-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Lottery
- Blockchain
- Web3
- Gaming
- Cryptocurrency
- Advertising
- Affiliate Marketing
- AI Agents
- Base
- Polygon
- USDC
- Smart Contracts
- A2A
---
