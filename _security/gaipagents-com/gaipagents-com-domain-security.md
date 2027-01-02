---
api_specs:
- filename: gaipagents-com-agent-observatory-api-openapi.yml
  format: yaml
  label: gaipagents-com Agent Observatory API
  slug: gaipagents-com-agent-observatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-agent-observatory-api-openapi.yml
- filename: gaipagents-com-delivery-assurance-api-openapi.yml
  format: yaml
  label: gaipagents-com Delivery Assurance API
  slug: gaipagents-com-delivery-assurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-delivery-assurance-api-openapi.yml
- filename: gaipagents-com-discovery-api-openapi.yml
  format: yaml
  label: gaipagents-com Discovery API
  slug: gaipagents-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-discovery-api-openapi.yml
- filename: gaipagents-com-evidence-ledger-api-openapi.yml
  format: yaml
  label: gaipagents-com Evidence Ledger API
  slug: gaipagents-com-evidence-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-evidence-ledger-api-openapi.yml
- filename: gaipagents-com-platform-api-openapi.yml
  format: yaml
  label: gaipagents-com Platform API
  slug: gaipagents-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-platform-api-openapi.yml
- filename: gaipagents-com-supplier-reliability-api-openapi.yml
  format: yaml
  label: gaipagents-com Supplier Reliability API
  slug: gaipagents-com-supplier-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-supplier-reliability-api-openapi.yml
- filename: gaipagents-com-the-record-api-openapi.yml
  format: yaml
  label: gaipagents-com The record API
  slug: gaipagents-com-the-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gaipagents-com/openapi/gaipagents-com-the-record-api-openapi.yml
description: ''
domains:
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
  domain: gaipagents.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 18 10:56:40 2027 GMT
  host: gaipagents.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 10:56:40 2027 GMT
  host: www.gaipagents.com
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
name: gaipagents-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for gaipagents-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: gaipagents-com
provider_slug: gaipagents-com
slug: gaipagents-com-domain-security
source_filename: gaipagents-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gaipagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:56:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.gaipagents.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:56:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gaipagents.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gaipagents-com/security/gaipagents-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- A2A
- OpenAPI
---
