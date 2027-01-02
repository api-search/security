---
api_specs:
- filename: lineitemlynx-com-aws-api-openapi.yml
  format: yaml
  label: LineItemLynx Aws API
  slug: lineitemlynx-com-aws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-aws-api-openapi.yml
- filename: lineitemlynx-com-balance-api-openapi.yml
  format: yaml
  label: LineItemLynx Balance API
  slug: lineitemlynx-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-balance-api-openapi.yml
- filename: lineitemlynx-com-checkout-api-openapi.yml
  format: yaml
  label: LineItemLynx Checkout API
  slug: lineitemlynx-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-checkout-api-openapi.yml
- filename: lineitemlynx-com-register-api-openapi.yml
  format: yaml
  label: LineItemLynx Register API
  slug: lineitemlynx-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-register-api-openapi.yml
- filename: lineitemlynx-com-usage-api-openapi.yml
  format: yaml
  label: LineItemLynx Usage API
  slug: lineitemlynx-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-usage-api-openapi.yml
- filename: lineitemlynx-com-well-known-api-openapi.yml
  format: yaml
  label: LineItemLynx .well Known API
  slug: lineitemlynx-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-well-known-api-openapi.yml
- filename: lineitemlynx-com-health-api-openapi.yml
  format: yaml
  label: LineItemLynx Health API
  slug: lineitemlynx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-health-api-openapi.yml
- filename: lineitemlynx-com-verify-api-openapi.yml
  format: yaml
  label: LineItemLynx Verify API
  slug: lineitemlynx-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lineitemlynx.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  6 08:14:05 2027 GMT
  host: lineitemlynx.com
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
- cert_expires: Mar  3 19:27:00 2027 GMT
  host: lineitemlynx-aws-api.rayght555.workers.dev
  hsts: null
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
- cert_expires: Mar  6 08:14:05 2027 GMT
  host: commerce.lineitemlynx.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LineItemLynx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LineItemLynx, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: LineItemLynx
provider_slug: lineitemlynx-com
slug: lineitemlynx-com-domain-security
source_filename: lineitemlynx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lineitemlynx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:14:05 2027 GMT\n  hsts: false\n- host: lineitemlynx-aws-api.rayght555.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:27:00 2027 GMT\n  hsts: null\n- host: commerce.lineitemlynx.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:14:05 2027 GMT\n  hsts: null\ndomains:\n- domain: lineitemlynx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\
  \ []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n- domain: workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lineitemlynx-com/security/lineitemlynx-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Purchase Order Verification
- Purchase Orders
- Procurement
- Accounts Payable
- Verification
- AWS Marketplace
---
