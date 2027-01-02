---
api_specs:
- filename: extraordinaire-ai-files-api-openapi.yml
  format: yaml
  label: Extraordinaire Files API
  slug: extraordinaire-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-files-api-openapi.yml
- filename: extraordinaire-ai-requests-api-openapi.yml
  format: yaml
  label: Extraordinaire Requests API
  slug: extraordinaire-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-requests-api-openapi.yml
- filename: extraordinaire-ai-sandbox-api-openapi.yml
  format: yaml
  label: Extraordinaire Sandbox API
  slug: extraordinaire-ai-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-sandbox-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:pierre.neuman@extraordinaire.ai"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: extraordinaire.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 21:53:49 2027 GMT
  host: extraordinaire.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Extraordinaire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Extraordinaire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Extraordinaire
provider_slug: extraordinaire-ai
slug: extraordinaire-ai-domain-security
source_filename: extraordinaire-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: extraordinaire.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:53:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: extraordinaire.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:pierre.neuman@extraordinaire.ai\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/extraordinaire-ai/security/extraordinaire-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Experts
- Marketplace
- Professional Services
- A2A
---
