---
api_specs:
- filename: holvi-account-information-api-openapi.yml
  format: yaml
  label: Holvi Account Information API
  slug: holvi-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holvi/openapi/holvi-account-information-api-openapi.yml
- filename: holvi-consent-api-openapi.yml
  format: yaml
  label: Holvi Consent API
  slug: holvi-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holvi/openapi/holvi-consent-api-openapi.yml
- filename: holvi-payment-initiation-api-openapi.yml
  format: yaml
  label: Holvi Payment Initiation API
  slug: holvi-payment-initiation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holvi/openapi/holvi-payment-initiation-api-openapi.yml
- filename: holvi-third-party-provider-api-openapi.yml
  format: yaml
  label: Holvi Third Party Provider API
  slug: holvi-third-party-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/holvi/openapi/holvi-third-party-provider-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: holvi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 19 05:08:10 2027 GMT
  host: www.holvi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.psd2.holvi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Holvi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Holvi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Holvi
provider_slug: holvi
slug: holvi-domain-security
source_filename: holvi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.holvi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 05:08:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.psd2.holvi.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: holvi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/holvi/security/holvi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Banking
- Fintech
- Payments
- Business Banking
- PSD2
- Open Banking
- SEPA
- Finland
---
