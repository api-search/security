---
api_specs:
- filename: litmus-hiring-invites-api-openapi.yml
  format: yaml
  label: Litmus Hiring Invites API
  slug: litmus-hiring-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus-hiring/openapi/litmus-hiring-invites-api-openapi.yml
- filename: litmus-hiring-roles-api-openapi.yml
  format: yaml
  label: Litmus Hiring Roles API
  slug: litmus-hiring-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus-hiring/openapi/litmus-hiring-roles-api-openapi.yml
- filename: litmus-hiring-submissions-api-openapi.yml
  format: yaml
  label: Litmus Hiring Submissions API
  slug: litmus-hiring-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litmus-hiring/openapi/litmus-hiring-submissions-api-openapi.yml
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
  domain: litmushiring.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 16:51:35 2027 GMT
  host: litmushiring.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 20:44:02 2027 GMT
  host: www.litmushiring.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Litmus Hiring Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Litmus Hiring, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Litmus Hiring
provider_slug: litmus-hiring
slug: litmus-hiring-domain-security
source_filename: litmus-hiring-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: litmushiring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:51:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.litmushiring.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 20:44:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: litmushiring.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/litmus-hiring/security/litmus-hiring-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hiring
- Recruiting
- Technical Assessment
- Developer Hiring
- MCP
- Interviewing
- Y Combinator
---
