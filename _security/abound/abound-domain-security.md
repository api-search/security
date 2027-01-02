---
api_specs:
- filename: abound-1099-int-api-openapi.yml
  format: yaml
  label: Abound 1099-INT API
  slug: abound-1099-int-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-1099-int-api-openapi.yml
- filename: abound-1099-k-api-openapi.yml
  format: yaml
  label: Abound 1099-K API
  slug: abound-1099-k-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-1099-k-api-openapi.yml
- filename: abound-1099-misc-api-openapi.yml
  format: yaml
  label: Abound 1099-MISC API
  slug: abound-1099-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-1099-misc-api-openapi.yml
- filename: abound-1099-nec-api-openapi.yml
  format: yaml
  label: Abound 1099-NEC API
  slug: abound-1099-nec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-1099-nec-api-openapi.yml
- filename: abound-access-tokens-api-openapi.yml
  format: yaml
  label: Abound Access Tokens API
  slug: abound-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-access-tokens-api-openapi.yml
- filename: abound-electronic-delivery-consents-api-openapi.yml
  format: yaml
  label: Abound Electronic Delivery Consents API
  slug: abound-electronic-delivery-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-electronic-delivery-consents-api-openapi.yml
- filename: abound-mailings-api-openapi.yml
  format: yaml
  label: Abound Mailings API
  slug: abound-mailings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-mailings-api-openapi.yml
- filename: abound-tax-treaties-api-openapi.yml
  format: yaml
  label: Abound Tax Treaties API
  slug: abound-tax-treaties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-tax-treaties-api-openapi.yml
- filename: abound-tin-verifications-api-openapi.yml
  format: yaml
  label: Abound TIN Verifications API
  slug: abound-tin-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-tin-verifications-api-openapi.yml
- filename: abound-users-api-openapi.yml
  format: yaml
  label: Abound Users API
  slug: abound-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-users-api-openapi.yml
- filename: abound-w-8ben-api-openapi.yml
  format: yaml
  label: Abound W-8BEN API
  slug: abound-w-8ben-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-w-8ben-api-openapi.yml
- filename: abound-w-8ben-e-api-openapi.yml
  format: yaml
  label: Abound W-8BEN-E API
  slug: abound-w-8ben-e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-w-8ben-e-api-openapi.yml
- filename: abound-w-9-api-openapi.yml
  format: yaml
  label: Abound W-9 API
  slug: abound-w-9-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abound/openapi/abound-w-9-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: npmjs.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: withabound.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 06:08:58 2027 GMT
  host: www.npmjs.com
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
- host: production-api.withabound.com
  https: false
  https_record:
    present: false
- host: sandbox-api.withabound.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Abound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abound, probed live across 3 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Abound
provider_slug: abound
slug: abound-domain-security
source_filename: abound-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.npmjs.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:08:58 2027 GMT\n  hsts: null\n- host: production-api.withabound.com\n  https_record:\n    present: false\n  https: false\n- host: sandbox-api.withabound.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: npmjs.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: withabound.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abound/security/abound-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Tax
- Tax Compliance
- Regulatory Compliance
- Financial Services
- Identity Verification
- Government
- Documents
- Webhook
- Retired
---
