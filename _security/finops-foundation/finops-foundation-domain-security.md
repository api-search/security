---
api_specs:
- filename: finops-foundation-contract-commitments-api-openapi.yml
  format: yaml
  label: FinOps Foundation Contract Commitments API
  slug: finops-foundation-contract-commitments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finops-foundation/openapi/finops-foundation-contract-commitments-api-openapi.yml
- filename: finops-foundation-cost-and-usage-api-openapi.yml
  format: yaml
  label: FinOps Foundation Cost and Usage API
  slug: finops-foundation-cost-and-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finops-foundation/openapi/finops-foundation-cost-and-usage-api-openapi.yml
- filename: finops-foundation-schema-metadata-api-openapi.yml
  format: yaml
  label: FinOps Foundation Schema Metadata API
  slug: finops-foundation-schema-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finops-foundation/openapi/finops-foundation-schema-metadata-api-openapi.yml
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
  domain: finops.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 18:02:41 2027 GMT
  host: www.finops.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:08:17 2027 GMT
  host: focus.finops.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FinOps Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FinOps Foundation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FinOps Foundation
provider_slug: finops-foundation
slug: finops-foundation-domain-security
source_filename: finops-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.finops.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:02:41 2027 GMT\n  hsts: false\n- host: focus.finops.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:08:17 2027 GMT\n  hsts: false\ndomains:\n- domain: finops.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finops-foundation/security/finops-foundation-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Budgets
- Costs
- FinOps
---
