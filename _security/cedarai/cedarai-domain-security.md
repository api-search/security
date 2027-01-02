---
api_specs:
- filename: cedarai-chargeservice-api-openapi.yml
  format: yaml
  label: Cedarai ChargeService API
  slug: cedarai-chargeservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-chargeservice-api-openapi.yml
- filename: cedarai-equipment-history-api-openapi.yml
  format: yaml
  label: Cedarai Equipment History API
  slug: cedarai-equipment-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-equipment-history-api-openapi.yml
- filename: cedarai-ims-api-openapi.yml
  format: yaml
  label: Cedarai Ims API
  slug: cedarai-ims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-ims-api-openapi.yml
- filename: cedarai-invoicesservice-api-openapi.yml
  format: yaml
  label: Cedarai InvoicesService API
  slug: cedarai-invoicesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-invoicesservice-api-openapi.yml
- filename: cedarai-lindaservice-api-openapi.yml
  format: yaml
  label: Cedarai LindaService API
  slug: cedarai-lindaservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-lindaservice-api-openapi.yml
- filename: cedarai-networkstructureservice-api-openapi.yml
  format: yaml
  label: Cedarai NetworkStructureService API
  slug: cedarai-networkstructureservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-networkstructureservice-api-openapi.yml
- filename: cedarai-quotesservice-api-openapi.yml
  format: yaml
  label: Cedarai QuotesService API
  slug: cedarai-quotesservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-quotesservice-api-openapi.yml
- filename: cedarai-truckloadtenderservice-api-openapi.yml
  format: yaml
  label: Cedarai TruckLoadTenderService API
  slug: cedarai-truckloadtenderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-truckloadtenderservice-api-openapi.yml
- filename: cedarai-workorderservice-api-openapi.yml
  format: yaml
  label: Cedarai WorkOrderService API
  slug: cedarai-workorderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cedarai/openapi/cedarai-workorderservice-api-openapi.yml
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
  domain: cedarai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: cedarai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 07:44:03 2027 GMT
  host: docs.cedarai.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: api-lg-k-h1.arms.cedarai.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cedarai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cedarai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cedarai
provider_slug: cedarai
slug: cedarai-domain-security
source_filename: cedarai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cedarai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cedarai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 07:44:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api-lg-k-h1.arms.cedarai.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cedarai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/cedarai/security/cedarai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Rail
- Transportation
- Logistics
- Freight
- Supply Chain
- Railcar Management
- Transportation Management System
- Fleet Management
- Artificial Intelligence
---
