---
api_specs:
- filename: spliceforms-account-data-inquiry-api-openapi.yml
  format: yaml
  label: Spliceforms account data inquiry API
  slug: spliceforms-account-data-inquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-account-data-inquiry-api-openapi.yml
- filename: spliceforms-branches-api-openapi.yml
  format: yaml
  label: Spliceforms Branches API
  slug: spliceforms-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-branches-api-openapi.yml
- filename: spliceforms-calculators-api-openapi.yml
  format: yaml
  label: Spliceforms Calculators API
  slug: spliceforms-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-calculators-api-openapi.yml
- filename: spliceforms-codesets-api-openapi.yml
  format: yaml
  label: Spliceforms Codesets API
  slug: spliceforms-codesets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-codesets-api-openapi.yml
- filename: spliceforms-consents-api-openapi.yml
  format: yaml
  label: Spliceforms Consents API
  slug: spliceforms-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-consents-api-openapi.yml
- filename: spliceforms-data-validations-api-openapi.yml
  format: yaml
  label: Spliceforms data validations API
  slug: spliceforms-data-validations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-data-validations-api-openapi.yml
- filename: spliceforms-form-capture-api-openapi.yml
  format: yaml
  label: Spliceforms Form Capture API
  slug: spliceforms-form-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-form-capture-api-openapi.yml
- filename: spliceforms-location-api-openapi.yml
  format: yaml
  label: Spliceforms Location API
  slug: spliceforms-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-location-api-openapi.yml
- filename: spliceforms-otp-auth-api-openapi.yml
  format: yaml
  label: Spliceforms OTP Auth API
  slug: spliceforms-otp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-otp-auth-api-openapi.yml
- filename: spliceforms-status-tracking-api-openapi.yml
  format: yaml
  label: Spliceforms Status Tracking API
  slug: spliceforms-status-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-status-tracking-api-openapi.yml
- filename: spliceforms-submission-api-openapi.yml
  format: yaml
  label: Spliceforms Submission API
  slug: spliceforms-submission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spliceforms/openapi/spliceforms-submission-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spliceforms.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: stitch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 21 22:59:50 2027 GMT
  host: spliceforms.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.stitch.spliceforms.com
  https: false
  https_record:
    present: false
- host: api.stitch.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spliceforms Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spliceforms, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Spliceforms
provider_slug: spliceforms
slug: spliceforms-domain-security
source_filename: spliceforms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spliceforms.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:59:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.stitch.spliceforms.com\n  https_record:\n    present: false\n  https: false\n- host: api.stitch.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: spliceforms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: stitch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spliceforms/security/spliceforms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- API Banking
- Open Banking
- Embedded Banking
- Fintech
- Developer Portal
- Banking
- India
---
