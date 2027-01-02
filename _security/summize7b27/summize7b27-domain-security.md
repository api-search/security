---
api_specs:
- filename: summize7b27-audit-events-api-openapi.yml
  format: yaml
  label: Summize Audit Events API
  slug: summize7b27-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-audit-events-api-openapi.yml
- filename: summize7b27-clause-manager-api-openapi.yml
  format: yaml
  label: Summize Clause Manager API
  slug: summize7b27-clause-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-clause-manager-api-openapi.yml
- filename: summize7b27-documents-api-openapi.yml
  format: yaml
  label: Summize Documents API
  slug: summize7b27-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-documents-api-openapi.yml
- filename: summize7b27-repository-api-openapi.yml
  format: yaml
  label: Summize Repository API
  slug: summize7b27-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-repository-api-openapi.yml
- filename: summize7b27-requests-api-openapi.yml
  format: yaml
  label: Summize Requests API
  slug: summize7b27-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-requests-api-openapi.yml
- filename: summize7b27-users-api-openapi.yml
  format: yaml
  label: Summize Users API
  slug: summize7b27-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/summize7b27/openapi/summize7b27-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: summize.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Feb  9 09:35:44 2027 GMT
  host: summize.com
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
name: Summize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Summize, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Summize
provider_slug: summize7b27
slug: summize7b27-domain-security
source_filename: summize7b27-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: summize.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:35:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: summize.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/summize7b27/security/summize7b27-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Contract Lifecycle Management
- Legal Tech
- Contract Management
- Artificial Intelligence
- Software-as-a-Service
---
