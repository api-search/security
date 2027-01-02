---
api_specs:
- filename: oversia-ai-approvals-api-openapi.yml
  format: yaml
  label: Oversia Approvals API
  slug: oversia-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-approvals-api-openapi.yml
- filename: oversia-ai-decisions-api-openapi.yml
  format: yaml
  label: Oversia Decisions API
  slug: oversia-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-decisions-api-openapi.yml
- filename: oversia-ai-evidence-api-openapi.yml
  format: yaml
  label: Oversia Evidence API
  slug: oversia-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-evidence-api-openapi.yml
- filename: oversia-ai-gate-api-openapi.yml
  format: yaml
  label: Oversia Gate API
  slug: oversia-ai-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-gate-api-openapi.yml
- filename: oversia-ai-reports-api-openapi.yml
  format: yaml
  label: Oversia Reports API
  slug: oversia-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-reports-api-openapi.yml
- filename: oversia-ai-systems-api-openapi.yml
  format: yaml
  label: Oversia Systems API
  slug: oversia-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-systems-api-openapi.yml
- filename: oversia-ai-usage-api-openapi.yml
  format: yaml
  label: Oversia Usage API
  slug: oversia-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-usage-api-openapi.yml
- filename: oversia-ai-verify-api-openapi.yml
  format: yaml
  label: Oversia Verify API
  slug: oversia-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-verify-api-openapi.yml
- filename: oversia-ai-webhooks-api-openapi.yml
  format: yaml
  label: Oversia Webhooks API
  slug: oversia-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: oversia.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 17 06:59:37 2027 GMT
  host: oversia.ai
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
name: Oversia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oversia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Oversia
provider_slug: oversia-ai
slug: oversia-ai-domain-security
source_filename: oversia-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oversia.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 06:59:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: oversia.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oversia-ai/security/oversia-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- AI Governance
- Compliance
- EU AI Act
- Human-in-the-loop
- MCP
- Agents
- Audit Trail
- Approvals
---
