---
api_specs:
- filename: backbase-approve-api-openapi.yml
  format: yaml
  label: BackBase Approve API
  slug: backbase-approve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-approve-api-openapi.yml
- filename: backbase-bbt-api-openapi.yml
  format: yaml
  label: BackBase Bbt API
  slug: backbase-bbt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-bbt-api-openapi.yml
- filename: backbase-patch-api-openapi.yml
  format: yaml
  label: BackBase Patch API
  slug: backbase-patch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-patch-api-openapi.yml
- filename: backbase-payment-orders-api-openapi.yml
  format: yaml
  label: BackBase Payment Orders API
  slug: backbase-payment-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-payment-orders-api-openapi.yml
- filename: backbase-test-api-openapi.yml
  format: yaml
  label: BackBase Test API
  slug: backbase-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-test-api-openapi.yml
- filename: backbase-utility-api-openapi.yml
  format: yaml
  label: BackBase Utility API
  slug: backbase-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-utility-api-openapi.yml
- filename: backbase-validate-api-openapi.yml
  format: yaml
  label: BackBase Validate API
  slug: backbase-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-validate-api-openapi.yml
- filename: backbase-wallet-api-openapi.yml
  format: yaml
  label: BackBase Wallet API
  slug: backbase-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/backbase/openapi/backbase-wallet-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: backbase.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 23 16:21:28 2027 GMT
  host: www.backbase.com
  hsts: false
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
- cert_expires: Mar  7 13:00:21 2027 GMT
  host: api.backbase.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BackBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BackBase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BackBase
provider_slug: backbase
slug: backbase-domain-security
source_filename: backbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.backbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:21:28 2027 GMT\n  hsts: false\n- host: api.backbase.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:00:21 2027 GMT\n  hsts: null\ndomains:\n- domain: backbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/backbase/security/backbase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Banking
- Fintech
- Digital Banking
- API Platform
- AI-native
---
