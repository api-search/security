---
api_specs:
- filename: tnt-audit-com-signup-api-openapi.yml
  format: yaml
  label: TNT House Signup API
  slug: tnt-audit-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-signup-api-openapi.yml
- filename: tnt-audit-com-token-risk-api-openapi.yml
  format: yaml
  label: TNT House Token Risk API
  slug: tnt-audit-com-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-token-risk-api-openapi.yml
- filename: tnt-audit-com-trial-api-openapi.yml
  format: yaml
  label: TNT House Trial API
  slug: tnt-audit-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-trial-api-openapi.yml
- filename: tnt-audit-com-webhooks-api-openapi.yml
  format: yaml
  label: TNT House Webhooks API
  slug: tnt-audit-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tnt-audit.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 26 23:57:39 2027 GMT
  host: tnt-audit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 02:24:36 2027 GMT
  host: www.tnt-audit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TNT House Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TNT House, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TNT House
provider_slug: tnt-audit-com
slug: tnt-audit-com-domain-security
source_filename: tnt-audit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tnt-audit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:57:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.tnt-audit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:24:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tnt-audit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tnt-audit-com/security/tnt-audit-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Audits
- Token Audits
- Solana
- DAO
---
