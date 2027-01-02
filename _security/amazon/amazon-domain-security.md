---
api_specs:
- filename: amazon-ad-groups-api-openapi.yml
  format: yaml
  label: Amazon Ad Groups API
  slug: amazon-ad-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-ad-groups-api-openapi.yml
- filename: amazon-campaigns-api-openapi.yml
  format: yaml
  label: Amazon Campaigns API
  slug: amazon-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-campaigns-api-openapi.yml
- filename: amazon-charge-permissions-api-openapi.yml
  format: yaml
  label: Amazon Charge Permissions API
  slug: amazon-charge-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-charge-permissions-api-openapi.yml
- filename: amazon-charges-api-openapi.yml
  format: yaml
  label: Amazon Charges API
  slug: amazon-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-charges-api-openapi.yml
- filename: amazon-checkout-sessions-api-openapi.yml
  format: yaml
  label: Amazon Checkout Sessions API
  slug: amazon-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-checkout-sessions-api-openapi.yml
- filename: amazon-keywords-api-openapi.yml
  format: yaml
  label: Amazon Keywords API
  slug: amazon-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-keywords-api-openapi.yml
- filename: amazon-profiles-api-openapi.yml
  format: yaml
  label: Amazon Profiles API
  slug: amazon-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-profiles-api-openapi.yml
- filename: amazon-refunds-api-openapi.yml
  format: yaml
  label: Amazon Refunds API
  slug: amazon-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-refunds-api-openapi.yml
- filename: amazon-reports-api-openapi.yml
  format: yaml
  label: Amazon Ads Reports API
  slug: amazon-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-reports-api-openapi.yml
- filename: amazon-targets-api-openapi.yml
  format: yaml
  label: Amazon Targets API
  slug: amazon-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon/openapi/amazon-targets-api-openapi.yml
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
  domain: amazon.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: May 22 23:59:59 2027 GMT
  host: developer.amazon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jul  1 23:59:59 2027 GMT
  host: www.amazon.com
  hsts: true
  hsts_max_age: 47474747
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 15 23:59:59 2027 GMT
  host: affiliate-program.amazon.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Amazon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Amazon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Amazon
provider_slug: amazon
slug: amazon-domain-security
source_filename: amazon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.amazon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 47474747\n- host: affiliate-program.amazon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 15 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: amazon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n\
  \  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/amazon/security/amazon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Amazon
- Advertising
- Alexa
- E-Commerce
- Marketplace
- Payments
- Voice
- Fortune 100
- Agentic Commerce
---
