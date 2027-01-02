---
api_specs:
- filename: filestage-io-comments-api-openapi.yml
  format: yaml
  label: Filestage Comments API
  slug: filestage-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-comments-api-openapi.yml
- filename: filestage-io-files-api-openapi.yml
  format: yaml
  label: Filestage Files API
  slug: filestage-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-files-api-openapi.yml
- filename: filestage-io-folders-api-openapi.yml
  format: yaml
  label: Filestage Folders API
  slug: filestage-io-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-folders-api-openapi.yml
- filename: filestage-io-project-templates-api-openapi.yml
  format: yaml
  label: Filestage Project templates API
  slug: filestage-io-project-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-project-templates-api-openapi.yml
- filename: filestage-io-projects-api-openapi.yml
  format: yaml
  label: Filestage Projects API
  slug: filestage-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-projects-api-openapi.yml
- filename: filestage-io-reviewer-groups-api-openapi.yml
  format: yaml
  label: Filestage Reviewer groups API
  slug: filestage-io-reviewer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviewer-groups-api-openapi.yml
- filename: filestage-io-reviews-api-openapi.yml
  format: yaml
  label: Filestage Reviews API
  slug: filestage-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-reviews-api-openapi.yml
- filename: filestage-io-sections-api-openapi.yml
  format: yaml
  label: Filestage Sections API
  slug: filestage-io-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-sections-api-openapi.yml
- filename: filestage-io-team-members-api-openapi.yml
  format: yaml
  label: Filestage Team members API
  slug: filestage-io-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-team-members-api-openapi.yml
- filename: filestage-io-webhooks-api-openapi.yml
  format: yaml
  label: Filestage Webhooks API
  slug: filestage-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/filestage-io/openapi/filestage-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: filestage.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 16 19:12:20 2027 GMT
  host: filestage.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Filestage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Filestage, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Filestage
provider_slug: filestage-io
slug: filestage-io-domain-security
source_filename: filestage-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: filestage.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 19:12:20 2027 GMT\n  hsts: null\ndomains:\n- domain: filestage.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/filestage-io/security/filestage-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Online Proofing
- Review And Approval
- Creative Collaboration
- Content Governance
- Marketing Compliance
- Workflow Automation
- MCP
- Webhook
---
