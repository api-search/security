---
api_specs:
- filename: trackstar-auth-api-openapi.yml
  format: yaml
  label: Trackstar Auth API
  slug: trackstar-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-auth-api-openapi.yml
- filename: trackstar-carrier-api-openapi.yml
  format: yaml
  label: Trackstar Carrier API
  slug: trackstar-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-carrier-api-openapi.yml
- filename: trackstar-cart-api-openapi.yml
  format: yaml
  label: Trackstar Cart API
  slug: trackstar-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-cart-api-openapi.yml
- filename: trackstar-erp-api-openapi.yml
  format: yaml
  label: Trackstar ERP API
  slug: trackstar-erp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-erp-api-openapi.yml
- filename: trackstar-events-api-openapi.yml
  format: yaml
  label: Trackstar Events API
  slug: trackstar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-events-api-openapi.yml
- filename: trackstar-freight-api-openapi.yml
  format: yaml
  label: Trackstar Freight API
  slug: trackstar-freight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-freight-api-openapi.yml
- filename: trackstar-integration-requests-api-openapi.yml
  format: yaml
  label: Trackstar Integration Requests API
  slug: trackstar-integration-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integration-requests-api-openapi.yml
- filename: trackstar-integrations-api-openapi.yml
  format: yaml
  label: Trackstar Integrations API
  slug: trackstar-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-integrations-api-openapi.yml
- filename: trackstar-sandbox-api-openapi.yml
  format: yaml
  label: Trackstar Sandbox API
  slug: trackstar-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-sandbox-api-openapi.yml
- filename: trackstar-schedules-api-openapi.yml
  format: yaml
  label: Trackstar Schedules API
  slug: trackstar-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-schedules-api-openapi.yml
- filename: trackstar-webhooks-api-openapi.yml
  format: yaml
  label: Trackstar Webhooks API
  slug: trackstar-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-webhooks-api-openapi.yml
- filename: trackstar-wms-api-openapi.yml
  format: yaml
  label: Trackstar Wms API
  slug: trackstar-wms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackstar/openapi/trackstar-wms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - apex-loadbalancer.netlify.com.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: trackstarhq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 23 14:53:49 2027 GMT
  host: www.trackstarhq.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trackstar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trackstar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Trackstar
provider_slug: trackstar
slug: trackstar-domain-security
source_filename: trackstar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trackstarhq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:53:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trackstarhq.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - apex-loadbalancer.netlify.com.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trackstar/security/trackstar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Supply Chain
- Logistics
- Warehouse Management
- E-Commerce
- Shipping
- Unified API
- Integrations
---
