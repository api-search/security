---
api_specs:
- filename: ohfax-com-auth-api-openapi.yml
  format: yaml
  label: Oh Fax Auth API
  slug: ohfax-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-auth-api-openapi.yml
- filename: ohfax-com-balance-api-openapi.yml
  format: yaml
  label: Oh Fax Balance API
  slug: ohfax-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-balance-api-openapi.yml
- filename: ohfax-com-checkout-api-openapi.yml
  format: yaml
  label: Oh Fax Checkout API
  slug: ohfax-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-checkout-api-openapi.yml
- filename: ohfax-com-dev-api-openapi.yml
  format: yaml
  label: Oh Fax Dev API
  slug: ohfax-com-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-dev-api-openapi.yml
- filename: ohfax-com-faxes-api-openapi.yml
  format: yaml
  label: Oh Fax Faxes API
  slug: ohfax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-faxes-api-openapi.yml
- filename: ohfax-com-health-api-openapi.yml
  format: yaml
  label: Oh Fax Health API
  slug: ohfax-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-health-api-openapi.yml
- filename: ohfax-com-pay-api-openapi.yml
  format: yaml
  label: Oh Fax Pay API
  slug: ohfax-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-pay-api-openapi.yml
- filename: ohfax-com-quotes-api-openapi.yml
  format: yaml
  label: Oh Fax Quotes API
  slug: ohfax-com-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ohfax-com/openapi/ohfax-com-quotes-api-openapi.yml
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
  domain: ohfax.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 19:36:52 2027 GMT
  host: ohfax.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 19:31:39 2027 GMT
  host: app.ohfax.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Oh Fax Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oh Fax, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Oh Fax
provider_slug: ohfax-com
slug: ohfax-com-domain-security
source_filename: ohfax-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ohfax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:36:52 2027 GMT\n  hsts: false\n- host: app.ohfax.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:31:39 2027 GMT\n  hsts: false\ndomains:\n- domain: ohfax.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ohfax-com/security/ohfax-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Fax
- Payments
- Cloud
- Communications
---
