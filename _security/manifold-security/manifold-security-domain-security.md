---
api_specs:
- filename: manifold-security-cost-api-openapi.yml
  format: yaml
  label: Manifold Security Cost API
  slug: manifold-security-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-cost-api-openapi.yml
- filename: manifold-security-devices-api-openapi.yml
  format: yaml
  label: Manifold Security Devices API
  slug: manifold-security-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-devices-api-openapi.yml
- filename: manifold-security-governance-api-openapi.yml
  format: yaml
  label: Manifold Security Governance API
  slug: manifold-security-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-governance-api-openapi.yml
- filename: manifold-security-threats-api-openapi.yml
  format: yaml
  label: Manifold Security Threats API
  slug: manifold-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-threats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: manifold.security
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - openai
  - slack
hosts:
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: www.manifold.security
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Manifold Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Manifold Security, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Manifold Security
provider_slug: manifold-security
slug: manifold-security-domain-security
source_filename: manifold-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.manifold.security\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: manifold.security\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - openai\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/manifold-security/security/manifold-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- AI Security
- Runtime Security
- Agent Governance
- MCP
- Cybersecurity
- Endpoint Security
- Enterprise Security
---
