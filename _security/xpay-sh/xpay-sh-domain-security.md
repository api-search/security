---
api_specs:
- filename: xpay-sh-rda-api-openapi.yml
  format: yaml
  label: xpay-sh Rda API
  slug: xpay-sh-rda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay-sh/openapi/xpay-sh-rda-api-openapi.yml
- filename: xpay-sh-rdas-api-openapi.yml
  format: yaml
  label: xpay-sh Rdas API
  slug: xpay-sh-rdas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay-sh/openapi/xpay-sh-rdas-api-openapi.yml
- filename: xpay-sh-run-api-openapi.yml
  format: yaml
  label: xpay-sh Run API
  slug: xpay-sh-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay-sh/openapi/xpay-sh-run-api-openapi.yml
- filename: xpay-sh-wallet-api-openapi.yml
  format: yaml
  label: xpay-sh Wallet API
  slug: xpay-sh-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpay-sh/openapi/xpay-sh-wallet-api-openapi.yml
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
  domain: xpay.sh
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 08:20:27 2027 GMT
  host: xpay.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 17:19:46 2027 GMT
  host: docs.xpay.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.xpay.sh
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: xpay-sh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xpay-sh, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: xpay-sh
provider_slug: xpay-sh
slug: xpay-sh-domain-security
source_filename: xpay-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xpay.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 08:20:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.xpay.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 17:19:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.xpay.sh\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: xpay.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xpay-sh/security/xpay-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Commerce
- Artificial Intelligence
- Software-as-a-Service
- Agent Readiness
---
