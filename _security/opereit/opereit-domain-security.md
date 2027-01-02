---
api_specs:
- filename: opereit-contracts-api-openapi.yml
  format: yaml
  label: Opereit Contracts API
  slug: opereit-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opereit/openapi/opereit-contracts-api-openapi.yml
- filename: opereit-invoice-audits-api-openapi.yml
  format: yaml
  label: Opereit Invoice Audits API
  slug: opereit-invoice-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opereit/openapi/opereit-invoice-audits-api-openapi.yml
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
  domain: opereit.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - slack
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opereit.com
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 16:32:47 2027 GMT
  host: www.opereit.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 07:50:48 2027 GMT
  host: developers.opereit.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.opereit.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Opereit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opereit, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Opereit
provider_slug: opereit
slug: opereit-domain-security
source_filename: opereit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.opereit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 16:32:47 2027 GMT\n  hsts: false\n- host: developers.opereit.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:50:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.opereit.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: opereit.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opereit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opereit/security/opereit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Logistics
- Supply Chain
- Shipping
- Invoice Auditing
- Cost Recovery
- Freight Audit
- Artificial Intelligence
- AI Agents
---
