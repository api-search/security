---
api_specs:
- filename: coupler-io-actions-api-openapi.yml
  format: yaml
  label: Coupler.io Actions API
  slug: coupler-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-actions-api-openapi.yml
- filename: coupler-io-agent-skills-api-openapi.yml
  format: yaml
  label: Coupler.io Agent Skills API
  slug: coupler-io-agent-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-agent-skills-api-openapi.yml
- filename: coupler-io-credentials-api-openapi.yml
  format: yaml
  label: Coupler.io Credentials API
  slug: coupler-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-credentials-api-openapi.yml
- filename: coupler-io-custom-dashboards-api-openapi.yml
  format: yaml
  label: Coupler.io Custom Dashboards API
  slug: coupler-io-custom-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-custom-dashboards-api-openapi.yml
- filename: coupler-io-dataflows-api-openapi.yml
  format: yaml
  label: Coupler.io Dataflows API
  slug: coupler-io-dataflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-dataflows-api-openapi.yml
- filename: coupler-io-datasets-api-openapi.yml
  format: yaml
  label: Coupler.io Datasets API
  slug: coupler-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-datasets-api-openapi.yml
- filename: coupler-io-integrations-api-openapi.yml
  format: yaml
  label: Coupler.io Integrations API
  slug: coupler-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-integrations-api-openapi.yml
- filename: coupler-io-templates-api-openapi.yml
  format: yaml
  label: Coupler.io Templates API
  slug: coupler-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-templates-api-openapi.yml
- filename: coupler-io-workspaces-api-openapi.yml
  format: yaml
  label: Coupler.io Workspaces API
  slug: coupler-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupler-io/openapi/coupler-io-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog"
  - 0 issuewild "amazon.com"
  - 0 issue "pki.goog"
  - 0 issuewild "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coupler.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
  - microsoft
  - stripe
hosts:
- cert_expires: Mar 19 02:57:18 2027 GMT
  host: coupler.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coupler.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupler.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coupler.io
provider_slug: coupler-io
slug: coupler-io-domain-security
source_filename: coupler-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coupler.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 02:57:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: coupler.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupler-io/security/coupler-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Integration
- ETL
- Analytics
- Business Intelligence
- Reporting
- Dashboards
- MCP
- AI Agents
- No-Code
---
