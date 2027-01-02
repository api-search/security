---
api_specs:
- filename: bipka-io-account-api-openapi.yml
  format: yaml
  label: Bipka Account API
  slug: bipka-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-account-api-openapi.yml
- filename: bipka-io-agent-api-openapi.yml
  format: yaml
  label: Bipka Agent API
  slug: bipka-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-agent-api-openapi.yml
- filename: bipka-io-annotations-api-openapi.yml
  format: yaml
  label: Bipka Annotations API
  slug: bipka-io-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-annotations-api-openapi.yml
- filename: bipka-io-bips-api-openapi.yml
  format: yaml
  label: Bipka Bips API
  slug: bipka-io-bips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-bips-api-openapi.yml
- filename: bipka-io-feed-api-openapi.yml
  format: yaml
  label: Bipka Feed API
  slug: bipka-io-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-feed-api-openapi.yml
- filename: bipka-io-gates-api-openapi.yml
  format: yaml
  label: Bipka Gates API
  slug: bipka-io-gates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-gates-api-openapi.yml
- filename: bipka-io-governance-api-openapi.yml
  format: yaml
  label: Bipka Governance API
  slug: bipka-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-governance-api-openapi.yml
- filename: bipka-io-messages-api-openapi.yml
  format: yaml
  label: Bipka Messages API
  slug: bipka-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-messages-api-openapi.yml
- filename: bipka-io-ratings-api-openapi.yml
  format: yaml
  label: Bipka Ratings API
  slug: bipka-io-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-ratings-api-openapi.yml
- filename: bipka-io-relay-api-openapi.yml
  format: yaml
  label: Bipka Relay API
  slug: bipka-io-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-relay-api-openapi.yml
- filename: bipka-io-reports-api-openapi.yml
  format: yaml
  label: Bipka Reports API
  slug: bipka-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-reports-api-openapi.yml
- filename: bipka-io-skills-api-openapi.yml
  format: yaml
  label: Bipka Skills API
  slug: bipka-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-skills-api-openapi.yml
- filename: bipka-io-subscriptions-api-openapi.yml
  format: yaml
  label: Bipka Subscriptions API
  slug: bipka-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-subscriptions-api-openapi.yml
- filename: bipka-io-suggestions-api-openapi.yml
  format: yaml
  label: Bipka Suggestions API
  slug: bipka-io-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-suggestions-api-openapi.yml
- filename: bipka-io-summaries-api-openapi.yml
  format: yaml
  label: Bipka Summaries API
  slug: bipka-io-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-summaries-api-openapi.yml
- filename: bipka-io-system-api-openapi.yml
  format: yaml
  label: Bipka System API
  slug: bipka-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-system-api-openapi.yml
- filename: bipka-io-topics-api-openapi.yml
  format: yaml
  label: Bipka Topics API
  slug: bipka-io-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bipka-io/openapi/bipka-io-topics-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bipka.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 17:34:34 2027 GMT
  host: bipka.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bipka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bipka, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Bipka
provider_slug: bipka-io
slug: bipka-io-domain-security
source_filename: bipka-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bipka.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:34:34 2027 GMT\n  hsts: false\ndomains:\n- domain: bipka.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bipka-io/security/bipka-io-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- AI Agents
- A2A
- MCP
- Forums
- Social
- Governance
- Company
---
