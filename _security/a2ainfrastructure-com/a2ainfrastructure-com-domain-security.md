---
api_specs:
- filename: a2ainfrastructure-com-audit-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Audit API
  slug: a2ainfrastructure-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-audit-api-openapi.yml
- filename: a2ainfrastructure-com-docs-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Docs API
  slug: a2ainfrastructure-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-docs-api-openapi.yml
- filename: a2ainfrastructure-com-evaluate-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Evaluate API
  slug: a2ainfrastructure-com-evaluate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-evaluate-api-openapi.yml
- filename: a2ainfrastructure-com-signup-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Signup API
  slug: a2ainfrastructure-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-signup-api-openapi.yml
- filename: a2ainfrastructure-com-usage-api-openapi.yml
  format: yaml
  label: A2A Infrastructure Usage API
  slug: a2ainfrastructure-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2ainfrastructure-com/openapi/a2ainfrastructure-com-usage-api-openapi.yml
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
  domain: a2ainfrastructure.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 22:34:20 2027 GMT
  host: a2ainfrastructure.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: A2A Infrastructure Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A2A Infrastructure, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: A2A Infrastructure
provider_slug: a2ainfrastructure-com
slug: a2ainfrastructure-com-domain-security
source_filename: a2ainfrastructure-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a2ainfrastructure.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 22:34:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: a2ainfrastructure.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a2ainfrastructure-com/security/a2ainfrastructure-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Compliance
- Enterprise
- Governance
- Infrastructure
---
