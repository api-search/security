---
api_specs:
- filename: magaya-invoices-api-openapi.yml
  format: yaml
  label: Magaya Invoices API
  slug: magaya-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magaya/openapi/magaya-invoices-api-openapi.yml
- filename: magaya-items-api-openapi.yml
  format: yaml
  label: Magaya Items API
  slug: magaya-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magaya/openapi/magaya-items-api-openapi.yml
- filename: magaya-shipments-api-openapi.yml
  format: yaml
  label: Magaya Shipments API
  slug: magaya-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magaya/openapi/magaya-shipments-api-openapi.yml
- filename: magaya-transactions-api-openapi.yml
  format: yaml
  label: Magaya Transactions API
  slug: magaya-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magaya/openapi/magaya-transactions-api-openapi.yml
- filename: magaya-warehouse-receipts-api-openapi.yml
  format: yaml
  label: Magaya Warehouse Receipts API
  slug: magaya-warehouse-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magaya/openapi/magaya-warehouse-receipts-api-openapi.yml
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
  domain: magaya.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: magayacloud.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Apr  6 14:52:45 2027 GMT
  host: www.magaya.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: systemid.magayacloud.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Magaya Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magaya, probed live across 2 host(s) and 2 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Magaya
provider_slug: magaya
slug: magaya-domain-security
source_filename: magaya-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.magaya.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 14:52:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: systemid.magayacloud.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: magaya.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: magayacloud.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magaya/security/magaya-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Supply Chain
- Freight Forwarding
- Warehouse Management
- Shipping
- Customs
- Transportation
---
