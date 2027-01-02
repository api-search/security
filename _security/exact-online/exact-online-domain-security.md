---
api_specs:
- filename: exact-online-crm-api-openapi.yml
  format: yaml
  label: Exact Online CRM API
  slug: exact-online-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-crm-api-openapi.yml
- filename: exact-online-financial-api-openapi.yml
  format: yaml
  label: Exact Online Financial API
  slug: exact-online-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-financial-api-openapi.yml
- filename: exact-online-logistics-api-openapi.yml
  format: yaml
  label: Exact Online Logistics API
  slug: exact-online-logistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-logistics-api-openapi.yml
- filename: exact-online-purchase-api-openapi.yml
  format: yaml
  label: Exact Online Purchase API
  slug: exact-online-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-purchase-api-openapi.yml
- filename: exact-online-sales-api-openapi.yml
  format: yaml
  label: Exact Online Sales API
  slug: exact-online-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-sales-api-openapi.yml
- filename: exact-online-system-api-openapi.yml
  format: yaml
  label: Exact Online System API
  slug: exact-online-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exact-online/openapi/exact-online-system-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: exact.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: exactonline.nl
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: www.exact.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: start.exactonline.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:59:59 2027 GMT
  host: start.exactonline.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Exact Online Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exact Online, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Exact Online
provider_slug: exact-online
slug: exact-online-domain-security
source_filename: exact-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: start.exactonline.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: null\n- host: start.exactonline.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: exact.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: exactonline.nl\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exact-online/security/exact-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounting
- ERP
- Invoicing
- Business Software
- CRM
- Financial Software
- Small Business
---
