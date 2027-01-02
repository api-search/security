---
api_specs:
- filename: transunion-authentication-service-api-openapi.yml
  format: yaml
  label: TransUnion Authentication Service API
  slug: transunion-authentication-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transunion/openapi/transunion-authentication-service-api-openapi.yml
- filename: transunion-signing-api-openapi.yml
  format: yaml
  label: TransUnion Signing API
  slug: transunion-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transunion/openapi/transunion-signing-api-openapi.yml
- filename: transunion-verification-api-openapi.yml
  format: yaml
  label: TransUnion Verification API
  slug: transunion-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transunion/openapi/transunion-verification-api-openapi.yml
- filename: transunion-verification-service-api-openapi.yml
  format: yaml
  label: TransUnion Verification Service API
  slug: transunion-verification-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transunion/openapi/transunion-verification-service-api-openapi.yml
- filename: transunion-verification-service-with-call-validation-treatment-cvt-api-openapi.yml
  format: yaml
  label: TransUnion Verification Service with Call Validation Treatment (CVT) API
  slug: transunion-verification-service-with-call-validation-treatment-cvt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transunion/openapi/transunion-verification-service-with-call-validation-treatment-cvt-api-openapi.yml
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
  domain: transunion.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - openai
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "entrust.net"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: iovation.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: www.transunion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: techservices.transunion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: api.iovation.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TransUnion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TransUnion, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TransUnion
provider_slug: transunion
slug: transunion-domain-security
source_filename: transunion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.transunion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\n- host: techservices.transunion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\n- host: api.iovation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: transunion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - openai\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n- domain: iovation.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"entrust.net\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transunion/security/transunion-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Credit Reporting
- Risk Management
- Identity
- Fraud Prevention
- Marketing
- Telecommunications
- Call Authentication
- STIR/SHAKEN
---
