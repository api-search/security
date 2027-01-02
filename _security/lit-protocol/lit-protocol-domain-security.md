---
api_specs:
- filename: lit-protocol-account-management-api-openapi.yml
  format: yaml
  label: Lit Protocol Account Management API
  slug: lit-protocol-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lit-protocol/openapi/lit-protocol-account-management-api-openapi.yml
- filename: lit-protocol-actions-api-openapi.yml
  format: yaml
  label: Lit Protocol Actions API
  slug: lit-protocol-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lit-protocol/openapi/lit-protocol-actions-api-openapi.yml
- filename: lit-protocol-billing-api-openapi.yml
  format: yaml
  label: Lit Protocol Billing API
  slug: lit-protocol-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lit-protocol/openapi/lit-protocol-billing-api-openapi.yml
- filename: lit-protocol-configuration-api-openapi.yml
  format: yaml
  label: Lit Protocol Configuration API
  slug: lit-protocol-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lit-protocol/openapi/lit-protocol-configuration-api-openapi.yml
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
  domain: litprotocol.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: litgateway.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 20:25:46 2027 GMT
  host: www.litprotocol.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 02:50:13 2027 GMT
  host: developer.litprotocol.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: serrano.litgateway.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch, certificate is not valid for ''serrano.lit'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lit Protocol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lit Protocol, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lit Protocol
provider_slug: lit-protocol
slug: lit-protocol-domain-security
source_filename: lit-protocol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.litprotocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:25:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.litprotocol.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 02:50:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: serrano.litgateway.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: Hostname mismatch,\n    certificate is not valid for ''serrano.lit'\n  hsts: null\ndomains:\n- domain: litprotocol.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: litgateway.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lit-protocol/security/lit-protocol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web3
- Key Management
- MPC
- Programmable Keys
- Lit Actions
---
