---
api_specs:
- filename: codeb-bridge-health-api-openapi.yml
  format: yaml
  label: CodeB Bridge Health API
  slug: codeb-bridge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-bridge-health-api-openapi.yml
- filename: codeb-chat-api-openapi.yml
  format: yaml
  label: CodeB Chat API
  slug: codeb-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-api-openapi.yml
- filename: codeb-chat-email-api-openapi.yml
  format: yaml
  label: CodeB Chat Email API
  slug: codeb-chat-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-email-api-openapi.yml
- filename: codeb-chat-widget-api-openapi.yml
  format: yaml
  label: CodeB Chat Widget API
  slug: codeb-chat-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-widget-api-openapi.yml
- filename: codeb-csc-rqes-api-openapi.yml
  format: yaml
  label: CodeB Csc Rqes API
  slug: codeb-csc-rqes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-csc-rqes-api-openapi.yml
- filename: codeb-eu-wallet-issuer-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Issuer API
  slug: codeb-eu-wallet-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-issuer-api-openapi.yml
- filename: codeb-eu-wallet-verifier-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Verifier API
  slug: codeb-eu-wallet-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-verifier-api-openapi.yml
- filename: codeb-lotl-api-openapi.yml
  format: yaml
  label: CodeB Lotl API
  slug: codeb-lotl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-lotl-api-openapi.yml
- filename: codeb-network-access-api-openapi.yml
  format: yaml
  label: CodeB Network Access API
  slug: codeb-network-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-network-access-api-openapi.yml
- filename: codeb-oidc-federation-api-openapi.yml
  format: yaml
  label: CodeB Oidc Federation API
  slug: codeb-oidc-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-federation-api-openapi.yml
- filename: codeb-oidc-op-api-openapi.yml
  format: yaml
  label: CodeB Oidc Op API
  slug: codeb-oidc-op-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-op-api-openapi.yml
- filename: codeb-pms-api-openapi.yml
  format: yaml
  label: CodeB Pms API
  slug: codeb-pms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-pms-api-openapi.yml
- filename: codeb-rp-cert-api-openapi.yml
  format: yaml
  label: CodeB Rp Cert API
  slug: codeb-rp-cert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-rp-cert-api-openapi.yml
- filename: codeb-signaling-api-openapi.yml
  format: yaml
  label: CodeB Signaling API
  slug: codeb-signaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-signaling-api-openapi.yml
- filename: codeb-sip-admin-api-openapi.yml
  format: yaml
  label: CodeB Sip Admin API
  slug: codeb-sip-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-sip-admin-api-openapi.yml
- filename: codeb-v1-rest-api-openapi.yml
  format: yaml
  label: CodeB V1 Rest API
  slug: codeb-v1-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-v1-rest-api-openapi.yml
- filename: codeb-well-known-api-openapi.yml
  format: yaml
  label: CodeB Well Known API
  slug: codeb-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-well-known-api-openapi.yml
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
  domain: codeb.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aloaha.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 10:41:20 2027 GMT
  host: www.codeb.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 10:42:43 2027 GMT
  host: phone.aloaha.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 13:29:35 2027 GMT
  host: phone.codeb.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CodeB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodeB, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CodeB
provider_slug: codeb
slug: codeb-domain-security
source_filename: codeb-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.codeb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:41:20 2027 GMT\n  hsts: false\n- host: phone.aloaha.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 10:42:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: phone.codeb.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 25 13:29:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: codeb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: aloaha.com\n  dnssec:\
  \ true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codeb/security/codeb-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Identity
- Security
- WebRTC
- On-Premises
- MFA
---
