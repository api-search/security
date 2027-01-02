---
api_specs:
- filename: veho-labels-api-openapi.yml
  format: yaml
  label: Veho Labels API
  slug: veho-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-labels-api-openapi.yml
- filename: veho-manifests-api-openapi.yml
  format: yaml
  label: Veho Manifests API
  slug: veho-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-manifests-api-openapi.yml
- filename: veho-merchants-api-openapi.yml
  format: yaml
  label: Veho Merchants API
  slug: veho-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-merchants-api-openapi.yml
- filename: veho-orders-api-openapi.yml
  format: yaml
  label: Veho Orders API
  slug: veho-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-orders-api-openapi.yml
- filename: veho-packages-api-openapi.yml
  format: yaml
  label: Veho Packages API
  slug: veho-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-packages-api-openapi.yml
- filename: veho-quotes-api-openapi.yml
  format: yaml
  label: Veho Quotes API
  slug: veho-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-quotes-api-openapi.yml
- filename: veho-webhooks-api-openapi.yml
  format: yaml
  label: Veho Webhooks API
  slug: veho-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-webhooks-api-openapi.yml
- filename: veho-zips-api-openapi.yml
  format: yaml
  label: Veho Zips API
  slug: veho-zips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veho/openapi/veho-zips-api-openapi.yml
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
  domain: shipveho.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 14 07:37:14 2027 GMT
  host: www.shipveho.com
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
- cert_expires: Mar 11 20:08:33 2027 GMT
  host: docs.api.shipveho.com
  hsts: null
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
- cert_expires: Jun  7 05:16:36 2027 GMT
  host: api.shipveho.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Veho Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veho, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Veho
provider_slug: veho
slug: veho-domain-security
source_filename: veho-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.shipveho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:37:14 2027 GMT\n  hsts: false\n- host: docs.api.shipveho.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 20:08:33 2027 GMT\n  hsts: null\n- host: api.shipveho.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 05:16:36 2027 GMT\n  hsts: null\ndomains:\n- domain: shipveho.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veho/security/veho-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Logistics
- Shipping
- Last Mile Delivery
- Package Tracking
- E-Commerce
- Webhook
- Delivery
---
