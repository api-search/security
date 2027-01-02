---
api_specs:
- filename: metamap-authentication-api-openapi.yml
  format: yaml
  label: MetaMap Authentication API
  slug: metamap-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-authentication-api-openapi.yml
- filename: metamap-background-checks-api-openapi.yml
  format: yaml
  label: MetaMap Background Checks API
  slug: metamap-background-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-background-checks-api-openapi.yml
- filename: metamap-credit-checks-api-openapi.yml
  format: yaml
  label: MetaMap Credit Checks API
  slug: metamap-credit-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-credit-checks-api-openapi.yml
- filename: metamap-custom-watchlists-api-openapi.yml
  format: yaml
  label: MetaMap Custom Watchlists API
  slug: metamap-custom-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-custom-watchlists-api-openapi.yml
- filename: metamap-email-checks-api-openapi.yml
  format: yaml
  label: MetaMap Email Checks API
  slug: metamap-email-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-email-checks-api-openapi.yml
- filename: metamap-govchecks-api-openapi.yml
  format: yaml
  label: MetaMap GovChecks API
  slug: metamap-govchecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-govchecks-api-openapi.yml
- filename: metamap-phone-checks-api-openapi.yml
  format: yaml
  label: MetaMap Phone Checks API
  slug: metamap-phone-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-phone-checks-api-openapi.yml
- filename: metamap-verifications-api-openapi.yml
  format: yaml
  label: MetaMap Verifications API
  slug: metamap-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-verifications-api-openapi.yml
- filename: metamap-watchlist-checks-api-openapi.yml
  format: yaml
  label: MetaMap Watchlist Checks API
  slug: metamap-watchlist-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-watchlist-checks-api-openapi.yml
- filename: metamap-webhooks-api-openapi.yml
  format: yaml
  label: MetaMap Webhooks API
  slug: metamap-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metamap/openapi/metamap-webhooks-api-openapi.yml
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
  domain: metamap.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - slack
hosts:
- cert_expires: Jun 22 14:51:12 2027 GMT
  host: www.metamap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 14:51:12 2027 GMT
  host: metamap.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 14:42:40 2027 GMT
  host: docs.metamap.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: MetaMap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MetaMap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MetaMap
provider_slug: metamap
slug: metamap-domain-security
source_filename: metamap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.metamap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 14:51:12 2027 GMT\n  hsts: false\n- host: metamap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 14:51:12 2027 GMT\n  hsts: false\n- host: docs.metamap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 14:42:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: metamap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - notion\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metamap/security/metamap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- KYC
- AML
- Compliance
- Biometrics
- Document Verification
- Face Matching
- Liveness
- Gov Check
- Watchlist
- Background Checks
- Credit Check
- Risk Management
- Fraud Prevention
- Onboarding
- Latin America
- Africa
- Mobile SDK
---
