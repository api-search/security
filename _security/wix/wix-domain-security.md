---
api_specs:
- filename: wix-asyncapi.yml
  format: yaml
  label: Wix Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/wix/refs/heads/main/asyncapi/wix-asyncapi.yml
- filename: wix-cart-api-openapi.yml
  format: yaml
  label: Wix Cart API
  slug: wix-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wix/openapi/wix-cart-api-openapi.yml
- filename: wix-checkout-api-openapi.yml
  format: yaml
  label: Wix Checkout API
  slug: wix-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wix/openapi/wix-checkout-api-openapi.yml
- filename: wix-orders-api-openapi.yml
  format: yaml
  label: Wix Orders API
  slug: wix-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wix/openapi/wix-orders-api-openapi.yml
- filename: wix-products-api-openapi.yml
  format: yaml
  label: Wix Products API
  slug: wix-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wix/openapi/wix-products-api-openapi.yml
- filename: wix-oauth-api-openapi.yml
  format: yaml
  label: Wix O Auth API
  slug: wix-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wix/openapi/wix-oauth-api-openapi.yml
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
  domain: wix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - globalsign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wixapis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 11:04:59 2027 GMT
  host: www.wix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 11:04:59 2027 GMT
  host: dev.wix.com
  hsts: true
  hsts_max_age: 120
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 11:36:55 2027 GMT
  host: www.wixapis.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wix
provider_slug: wix
slug: wix-domain-security
source_filename: wix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.wix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 11:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 120\n- host: www.wixapis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 11:36:55 2027 GMT\n  hsts: null\ndomains:\n- domain: wix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wixapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wix/security/wix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CMS
- E-Commerce
- Headless
- Website Builder
---
