---
api_specs:
- filename: triodos-bank-uk-account-information-service-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Account Information Service API
  slug: triodos-bank-uk-account-information-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-account-information-service-api-openapi.yml
- filename: triodos-bank-uk-authorization-endpoint-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Authorization Endpoint API
  slug: triodos-bank-uk-authorization-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-authorization-endpoint-api-openapi.yml
- filename: triodos-bank-uk-client-registration-endpoint-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Client Registration Endpoint API
  slug: triodos-bank-uk-client-registration-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-client-registration-endpoint-api-openapi.yml
- filename: triodos-bank-uk-configuration-endpoint-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Configuration Endpoint API
  slug: triodos-bank-uk-configuration-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-configuration-endpoint-api-openapi.yml
- filename: triodos-bank-uk-confirmation-of-funds-service-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Confirmation of Funds Service API
  slug: triodos-bank-uk-confirmation-of-funds-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-confirmation-of-funds-service-api-openapi.yml
- filename: triodos-bank-uk-extended-account-information-service-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Extended Account Information Service API
  slug: triodos-bank-uk-extended-account-information-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-extended-account-information-service-api-openapi.yml
- filename: triodos-bank-uk-initial-access-token-service-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Initial Access Token Service API
  slug: triodos-bank-uk-initial-access-token-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-initial-access-token-service-api-openapi.yml
- filename: triodos-bank-uk-payment-initiation-service-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Payment Initiation Service API
  slug: triodos-bank-uk-payment-initiation-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-payment-initiation-service-api-openapi.yml
- filename: triodos-bank-uk-token-endpoint-api-openapi.yml
  format: yaml
  label: Triodos Bank UK Token Endpoint API
  slug: triodos-bank-uk-token-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-token-endpoint-api-openapi.yml
- filename: triodos-bank-uk-userinfo-endpoint-api-openapi.yml
  format: yaml
  label: Triodos Bank UK UserInfo Endpoint API
  slug: triodos-bank-uk-userinfo-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triodos-bank-uk/openapi/triodos-bank-uk-userinfo-endpoint-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: triodos.co.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: triodos.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 10 10:36:45 2027 GMT
  host: www.triodos.co.uk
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
- cert_expires: Jan 28 13:45:03 2027 GMT
  host: developer.triodos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 27 14:56:20 2027 GMT
  host: api-ma.triodos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Triodos Bank UK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Triodos Bank UK, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Triodos Bank UK
provider_slug: triodos-bank-uk
slug: triodos-bank-uk-domain-security
source_filename: triodos-bank-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.triodos.co.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 10:36:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.triodos.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 13:45:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-ma.triodos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 14:56:20 2027 GMT\n  hsts: null\ndomains:\n- domain: triodos.co.uk\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 2\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: triodos.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/triodos-bank-uk/security/triodos-bank-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial Services
- Banking
- Open Banking
- PSD2
- XS2A
- Berlin Group
- United Kingdom
- Payments
- Account Information
- Confirmation of Funds
- Ethical Banking
- Sustainable Finance
- Specialist Lender
---
