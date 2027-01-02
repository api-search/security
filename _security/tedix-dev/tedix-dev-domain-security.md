---
api_specs:
- filename: tedix-dev-app-adapters-api-openapi.yml
  format: yaml
  label: Tedix App Adapters API
  slug: tedix-dev-app-adapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-adapters-api-openapi.yml
- filename: tedix-dev-app-tools-api-openapi.yml
  format: yaml
  label: Tedix App Tools API
  slug: tedix-dev-app-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-app-tools-api-openapi.yml
- filename: tedix-dev-apps-api-openapi.yml
  format: yaml
  label: Tedix Apps API
  slug: tedix-dev-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-apps-api-openapi.yml
- filename: tedix-dev-audit-api-openapi.yml
  format: yaml
  label: Tedix Audit API
  slug: tedix-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-audit-api-openapi.yml
- filename: tedix-dev-billing-api-openapi.yml
  format: yaml
  label: Tedix Billing API
  slug: tedix-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-billing-api-openapi.yml
- filename: tedix-dev-catalog-api-openapi.yml
  format: yaml
  label: Tedix Catalog API
  slug: tedix-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-catalog-api-openapi.yml
- filename: tedix-dev-members-api-openapi.yml
  format: yaml
  label: Tedix Members API
  slug: tedix-dev-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-members-api-openapi.yml
- filename: tedix-dev-org-usage-api-openapi.yml
  format: yaml
  label: Tedix Org Usage API
  slug: tedix-dev-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-org-usage-api-openapi.yml
- filename: tedix-dev-organizations-api-openapi.yml
  format: yaml
  label: Tedix Organizations API
  slug: tedix-dev-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-organizations-api-openapi.yml
- filename: tedix-dev-tedi-app-assignments-api-openapi.yml
  format: yaml
  label: Tedix Tedi App Assignments API
  slug: tedix-dev-tedi-app-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-app-assignments-api-openapi.yml
- filename: tedix-dev-tedi-usage-api-openapi.yml
  format: yaml
  label: Tedix Tedi Usage API
  slug: tedix-dev-tedi-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedi-usage-api-openapi.yml
- filename: tedix-dev-tedis-api-openapi.yml
  format: yaml
  label: Tedix Tedis API
  slug: tedix-dev-tedis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tedis-api-openapi.yml
- filename: tedix-dev-templates-api-openapi.yml
  format: yaml
  label: Tedix Templates API
  slug: tedix-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-templates-api-openapi.yml
- filename: tedix-dev-tenant-catalog-api-openapi.yml
  format: yaml
  label: Tedix Tenant Catalog API
  slug: tedix-dev-tenant-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tedix-dev/openapi/tedix-dev-tenant-catalog-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tedix.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 13 20:19:45 2027 GMT
  host: tedix.dev
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:33:51 2027 GMT
  host: api.tedix.dev
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tedix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tedix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tedix
provider_slug: tedix-dev
slug: tedix-dev-domain-security
source_filename: tedix-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tedix.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:19:45 2027 GMT\n  hsts: null\n- host: api.tedix.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:33:51 2027 GMT\n  hsts: false\ndomains:\n- domain: tedix.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tedix-dev/security/tedix-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Enterprise
- Infrastructure
- Collaboration
- Data Governance
---
