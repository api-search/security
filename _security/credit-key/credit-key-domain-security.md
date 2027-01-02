---
api_specs:
- filename: credit-key-authentication-api-openapi.yml
  format: yaml
  label: Credit Key Authentication API
  slug: credit-key-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-authentication-api-openapi.yml
- filename: credit-key-companies-api-openapi.yml
  format: yaml
  label: Credit Key Companies API
  slug: credit-key-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-companies-api-openapi.yml
- filename: credit-key-hosted-api-openapi.yml
  format: yaml
  label: Credit Key Hosted API
  slug: credit-key-hosted-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-hosted-api-openapi.yml
- filename: credit-key-orders-api-openapi.yml
  format: yaml
  label: Credit Key Orders API
  slug: credit-key-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-orders-api-openapi.yml
- filename: credit-key-webhooks-api-openapi.yml
  format: yaml
  label: Credit Key Webhooks API
  slug: credit-key-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credit-key/openapi/credit-key-webhooks-api-openapi.yml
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
  domain: creditkey.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: www.creditkey.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Credit Key Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credit Key, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Credit Key
provider_slug: credit-key
slug: credit-key-domain-security
source_filename: credit-key-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.creditkey.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: creditkey.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credit-key/security/credit-key-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- B2B Payments
- Financing
- Buy Now Pay Later
- Credit
- Wholesale
---
