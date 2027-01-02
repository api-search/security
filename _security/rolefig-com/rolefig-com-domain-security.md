---
api_specs:
- filename: rolefig-com-companies-api-openapi.yml
  format: yaml
  label: Rolefig Companies API
  slug: rolefig-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-companies-api-openapi.yml
- filename: rolefig-com-employer-api-openapi.yml
  format: yaml
  label: Rolefig Employer API
  slug: rolefig-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-employer-api-openapi.yml
- filename: rolefig-com-me-api-openapi.yml
  format: yaml
  label: Rolefig Me API
  slug: rolefig-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-me-api-openapi.yml
- filename: rolefig-com-openings-api-openapi.yml
  format: yaml
  label: Rolefig Openings API
  slug: rolefig-com-openings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-openings-api-openapi.yml
- filename: rolefig-com-publisher-api-openapi.yml
  format: yaml
  label: Rolefig Publisher API
  slug: rolefig-com-publisher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rolefig-com/openapi/rolefig-com-publisher-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: rolefig.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 22:44:24 2027 GMT
  host: rolefig.com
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
name: Rolefig Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rolefig, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Rolefig
provider_slug: rolefig-com
slug: rolefig-com-domain-security
source_filename: rolefig-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rolefig.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 22:44:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rolefig.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rolefig-com/security/rolefig-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Job Board
- Hiring
- Pay Transparency
- Salary Calculator
- API Integrations
---
