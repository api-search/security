---
api_specs:
- filename: bitflyer-account-api-openapi.yml
  format: yaml
  label: bitFlyer Account API
  slug: bitflyer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-account-api-openapi.yml
- filename: bitflyer-assets-api-openapi.yml
  format: yaml
  label: bitFlyer Assets API
  slug: bitflyer-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-assets-api-openapi.yml
- filename: bitflyer-chat-api-openapi.yml
  format: yaml
  label: bitFlyer Chat API
  slug: bitflyer-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-chat-api-openapi.yml
- filename: bitflyer-deposits-and-withdrawals-api-openapi.yml
  format: yaml
  label: bitFlyer Deposits and Withdrawals API
  slug: bitflyer-deposits-and-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-deposits-and-withdrawals-api-openapi.yml
- filename: bitflyer-markets-api-openapi.yml
  format: yaml
  label: bitFlyer Markets API
  slug: bitflyer-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-markets-api-openapi.yml
- filename: bitflyer-trading-api-openapi.yml
  format: yaml
  label: bitFlyer Trading API
  slug: bitflyer-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitflyer/openapi/bitflyer-trading-api-openapi.yml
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
  domain: bitflyer.com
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
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: bitflyer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: lightning.bitflyer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: api.bitflyer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: bitFlyer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bitFlyer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: bitFlyer
provider_slug: bitflyer
slug: bitflyer-domain-security
source_filename: bitflyer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitflyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: null\n- host: lightning.bitflyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bitflyer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bitflyer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/bitflyer/security/bitflyer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Japan
---
