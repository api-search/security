---
api_specs:
- filename: agechecker-net-sessions-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Sessions API
  slug: agechecker-net-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-sessions-api-openapi.yml
- filename: agechecker-net-verification-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Verification API
  slug: agechecker-net-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-verification-api-openapi.yml
- filename: agechecker-net-webhooks-api-openapi.yml
  format: yaml
  label: AgeChecker.Net Webhooks API
  slug: agechecker-net-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agechecker-net/openapi/agechecker-net-webhooks-api-openapi.yml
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
  domain: agechecker.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: agechecker.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 30 23:59:59 2027 GMT
  host: api.agechecker.net
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AgeChecker.Net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgeChecker.Net, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AgeChecker.Net
provider_slug: agechecker-net
slug: agechecker-net-domain-security
source_filename: agechecker-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agechecker.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.agechecker.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: agechecker.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agechecker-net/security/agechecker-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Age Verification
- Identity
- Compliance
- Regulatory
- E-Commerce
---
