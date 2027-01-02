---
api_specs:
- filename: bankid-auth-api-openapi.yml
  format: yaml
  label: BankID Auth API
  slug: bankid-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-auth-api-openapi.yml
- filename: bankid-cancel-api-openapi.yml
  format: yaml
  label: BankID Cancel API
  slug: bankid-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-cancel-api-openapi.yml
- filename: bankid-collect-api-openapi.yml
  format: yaml
  label: BankID Collect API
  slug: bankid-collect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-collect-api-openapi.yml
- filename: bankid-other-api-openapi.yml
  format: yaml
  label: BankID Other API
  slug: bankid-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-other-api-openapi.yml
- filename: bankid-payment-api-openapi.yml
  format: yaml
  label: BankID Payment API
  slug: bankid-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-payment-api-openapi.yml
- filename: bankid-phone-api-openapi.yml
  format: yaml
  label: BankID Phone API
  slug: bankid-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-phone-api-openapi.yml
- filename: bankid-sign-api-openapi.yml
  format: yaml
  label: BankID Sign API
  slug: bankid-sign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bankid/openapi/bankid-sign-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:abuse@bankid.com"
  - 128 issue "digicert.com"
  - 128 issuewild ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: bankid.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - microsoft
hosts:
- cert_expires: Jan  9 23:59:59 2027 GMT
  host: www.bankid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: developers.bankid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: appapi2.bankid.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BankID Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BankID, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: BankID
provider_slug: bankid
slug: bankid-domain-security
source_filename: bankid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bankid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.bankid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: appapi2.bankid.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get\n    local issuer certificate (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: bankid.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 iodef \"mailto:abuse@bankid.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issuewild \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - microsoft\n  mx: 1\n \
  \ null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bankid/security/bankid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Authentication
- eIDAS
- Digital Identity
- Sweden
---
