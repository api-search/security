---
api_specs:
- filename: since-dev-agent-api-openapi.yml
  format: yaml
  label: Since.dev Agent API
  slug: since-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-agent-api-openapi.yml
- filename: since-dev-calendar-api-openapi.yml
  format: yaml
  label: Since.dev Calendar API
  slug: since-dev-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-api-openapi.yml
- filename: since-dev-calendar-ics-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.ics API
  slug: since-dev-calendar-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-ics-api-openapi.yml
- filename: since-dev-calendar-rss-api-openapi.yml
  format: yaml
  label: Since.dev Calendar.rss API
  slug: since-dev-calendar-rss-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-calendar-rss-api-openapi.yml
- filename: since-dev-changes-api-openapi.yml
  format: yaml
  label: Since.dev Changes API
  slug: since-dev-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-api-openapi.yml
- filename: since-dev-changes-ics-api-openapi.yml
  format: yaml
  label: Since.dev Changes.ics API
  slug: since-dev-changes-ics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-changes-ics-api-openapi.yml
- filename: since-dev-check-api-openapi.yml
  format: yaml
  label: Since.dev Check API
  slug: since-dev-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-check-api-openapi.yml
- filename: since-dev-impact-api-openapi.yml
  format: yaml
  label: Since.dev Impact API
  slug: since-dev-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-impact-api-openapi.yml
- filename: since-dev-index-api-openapi.yml
  format: yaml
  label: Since.dev Index API
  slug: since-dev-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-index-api-openapi.yml
- filename: since-dev-packages-api-openapi.yml
  format: yaml
  label: Since.dev Packages API
  slug: since-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-packages-api-openapi.yml
- filename: since-dev-repos-api-openapi.yml
  format: yaml
  label: Since.dev Repos API
  slug: since-dev-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-repos-api-openapi.yml
- filename: since-dev-scan-api-openapi.yml
  format: yaml
  label: Since.dev Scan API
  slug: since-dev-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-scan-api-openapi.yml
- filename: since-dev-since-api-openapi.yml
  format: yaml
  label: Since.dev Since API
  slug: since-dev-since-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-since-api-openapi.yml
- filename: since-dev-stack-api-openapi.yml
  format: yaml
  label: Since.dev Stack API
  slug: since-dev-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stack-api-openapi.yml
- filename: since-dev-stats-api-openapi.yml
  format: yaml
  label: Since.dev Stats API
  slug: since-dev-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-stats-api-openapi.yml
- filename: since-dev-watches-api-openapi.yml
  format: yaml
  label: Since.dev Watches API
  slug: since-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-watches-api-openapi.yml
- filename: since-dev-webhooks-api-openapi.yml
  format: yaml
  label: Since.dev Webhooks API
  slug: since-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/since-dev/openapi/since-dev-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: since.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 10:50:43 2027 GMT
  host: since.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.since.dev
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Since.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Since.dev, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Since.dev
provider_slug: since-dev
slug: since-dev-domain-security
source_filename: since-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: since.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:50:43 2027 GMT\n  hsts: null\n- host: api.since.dev\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: since.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/since-dev/security/since-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Dependency Management
- Software Maintenance
- Breaking Changes
- Developer Tools
- MCP
- AI Agents
- Package Registries
---
