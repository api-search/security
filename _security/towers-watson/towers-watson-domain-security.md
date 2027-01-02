---
api_specs:
- filename: towers-watson-benefits-api-openapi.yml
  format: yaml
  label: Towers Watson Benefits API
  slug: towers-watson-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/towers-watson/openapi/towers-watson-benefits-api-openapi.yml
- filename: towers-watson-cases-api-openapi.yml
  format: yaml
  label: Towers Watson Cases API
  slug: towers-watson-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/towers-watson/openapi/towers-watson-cases-api-openapi.yml
- filename: towers-watson-content-api-openapi.yml
  format: yaml
  label: Towers Watson Content API
  slug: towers-watson-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/towers-watson/openapi/towers-watson-content-api-openapi.yml
- filename: towers-watson-employees-api-openapi.yml
  format: yaml
  label: Towers Watson Employees API
  slug: towers-watson-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/towers-watson/openapi/towers-watson-employees-api-openapi.yml
- filename: towers-watson-total-rewards-api-openapi.yml
  format: yaml
  label: Towers Watson Total Rewards API
  slug: towers-watson-total-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/towers-watson/openapi/towers-watson-total-rewards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wtwco.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 27 01:45:38 2027 GMT
  host: www.wtwco.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.wtwco.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Towers Watson Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Towers Watson, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Towers Watson
provider_slug: towers-watson
slug: towers-watson-domain-security
source_filename: towers-watson-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wtwco.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 01:45:38 2027 GMT\n  hsts: null\n- host: api.wtwco.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: wtwco.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/towers-watson/security/towers-watson-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Human Resources
- Risk Management
- Benefits
- Consulting
- Actuarial
- Insurance Brokerage
- Human Capital
- Employee Benefits
---
