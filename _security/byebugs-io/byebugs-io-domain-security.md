---
api_specs:
- filename: byebugs-io-issues-api-openapi.yml
  format: yaml
  label: ByeBugs Issues API
  slug: byebugs-io-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-issues-api-openapi.yml
- filename: byebugs-io-members-api-openapi.yml
  format: yaml
  label: ByeBugs Members API
  slug: byebugs-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-members-api-openapi.yml
- filename: byebugs-io-organization-api-openapi.yml
  format: yaml
  label: ByeBugs Organization API
  slug: byebugs-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-organization-api-openapi.yml
- filename: byebugs-io-projects-api-openapi.yml
  format: yaml
  label: ByeBugs Projects API
  slug: byebugs-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-projects-api-openapi.yml
- filename: byebugs-io-teams-api-openapi.yml
  format: yaml
  label: ByeBugs Teams API
  slug: byebugs-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/byebugs-io/openapi/byebugs-io-teams-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: byebugs.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 15:22:29 2027 GMT
  host: byebugs.io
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
name: ByeBugs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ByeBugs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ByeBugs
provider_slug: byebugs-io
slug: byebugs-io-domain-security
source_filename: byebugs-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: byebugs.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:22:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: byebugs.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/byebugs-io/security/byebugs-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Error Tracking
- Monitoring
- Observability
- Sentry Compatible
- Debugging
- MCP
- AI Agents
---
