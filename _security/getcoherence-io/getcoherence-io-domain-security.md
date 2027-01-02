---
api_specs:
- filename: getcoherence-io-activity-api-openapi.yml
  format: yaml
  label: Coherence Activity API
  slug: getcoherence-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-activity-api-openapi.yml
- filename: getcoherence-io-agents-api-openapi.yml
  format: yaml
  label: Coherence Agents API
  slug: getcoherence-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-agents-api-openapi.yml
- filename: getcoherence-io-identity-api-openapi.yml
  format: yaml
  label: Coherence Identity API
  slug: getcoherence-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-identity-api-openapi.yml
- filename: getcoherence-io-meta-api-openapi.yml
  format: yaml
  label: Coherence Meta API
  slug: getcoherence-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-meta-api-openapi.yml
- filename: getcoherence-io-modules-api-openapi.yml
  format: yaml
  label: Coherence Modules API
  slug: getcoherence-io-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-modules-api-openapi.yml
- filename: getcoherence-io-records-api-openapi.yml
  format: yaml
  label: Coherence Records API
  slug: getcoherence-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-records-api-openapi.yml
- filename: getcoherence-io-references-api-openapi.yml
  format: yaml
  label: Coherence References API
  slug: getcoherence-io-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-references-api-openapi.yml
- filename: getcoherence-io-search-api-openapi.yml
  format: yaml
  label: Coherence Search API
  slug: getcoherence-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcoherence-io/openapi/getcoherence-io-search-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getcoherence.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Feb  8 11:20:46 2027 GMT
  host: getcoherence.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coherence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coherence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coherence
provider_slug: getcoherence-io
slug: getcoherence-io-domain-security
source_filename: getcoherence-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getcoherence.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:20:46 2027 GMT\n  hsts: false\ndomains:\n- domain: getcoherence.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getcoherence-io/security/getcoherence-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- CRM
- XRM
- Customer Operations
- AI Agents
- Email
- Calendar
- Workflow Automation
- MCP
- No-Code
---
