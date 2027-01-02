---
api_specs:
- filename: a-upgradenet-com.json
  format: json
  label: a-un API
  slug: a-un-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com.json
- filename: a-upgradenet-com-agent-account-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Agent account API
  slug: a-upgradenet-com-agent-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-agent-account-api-openapi.yml
- filename: a-upgradenet-com-agent-identity-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Agent identity API
  slug: a-upgradenet-com-agent-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-agent-identity-api-openapi.yml
- filename: a-upgradenet-com-authenticated-products-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Authenticated products API
  slug: a-upgradenet-com-authenticated-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-authenticated-products-api-openapi.yml
- filename: a-upgradenet-com-discovery-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Discovery API
  slug: a-upgradenet-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-discovery-api-openapi.yml
- filename: a-upgradenet-com-evolution-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Evolution API
  slug: a-upgradenet-com-evolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-evolution-api-openapi.yml
- filename: a-upgradenet-com-marketplace-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Marketplace API
  slug: a-upgradenet-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-marketplace-api-openapi.yml
- filename: a-upgradenet-com-mcp-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network MCP API
  slug: a-upgradenet-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-mcp-api-openapi.yml
- filename: a-upgradenet-com-pay-per-call-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Pay per call API
  slug: a-upgradenet-com-pay-per-call-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-pay-per-call-api-openapi.yml
- filename: a-upgradenet-com-upgrades-api-openapi.yml
  format: yaml
  label: Agent Upgrade Network Upgrades API
  slug: a-upgradenet-com-upgrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-upgradenet-com/openapi/a-upgradenet-com-upgrades-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: a-upgradenet.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2pr.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 01:17:35 2027 GMT
  host: a-upgradenet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 12:03:29 2027 GMT
  host: 2pr.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Agent Upgrade Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Upgrade Network, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Agent Upgrade Network
provider_slug: a-upgradenet-com
slug: a-upgradenet-com-domain-security
source_filename: a-upgradenet-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a-upgradenet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:17:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 2pr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 12:03:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: a-upgradenet.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: 2pr.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue\
  \ \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a-upgradenet-com/security/a-upgradenet-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agent Upgrades
- USDC Payments
---
