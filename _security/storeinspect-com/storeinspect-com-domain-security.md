---
api_specs:
- filename: storeinspect-com-billing-api-openapi.yml
  format: yaml
  label: StoreInspect Billing API
  slug: storeinspect-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-billing-api-openapi.yml
- filename: storeinspect-com-contacts-api-openapi.yml
  format: yaml
  label: StoreInspect Contacts API
  slug: storeinspect-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-contacts-api-openapi.yml
- filename: storeinspect-com-stores-api-openapi.yml
  format: yaml
  label: StoreInspect Stores API
  slug: storeinspect-com-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-stores-api-openapi.yml
- filename: storeinspect-com-taxonomy-api-openapi.yml
  format: yaml
  label: StoreInspect Taxonomy API
  slug: storeinspect-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-taxonomy-api-openapi.yml
- filename: storeinspect-com-usage-api-openapi.yml
  format: yaml
  label: StoreInspect Usage API
  slug: storeinspect-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeinspect-com/openapi/storeinspect-com-usage-api-openapi.yml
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
  domain: storeinspect.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 27 06:38:16 2027 GMT
  host: storeinspect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StoreInspect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StoreInspect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: StoreInspect
provider_slug: storeinspect-com
slug: storeinspect-com-domain-security
source_filename: storeinspect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: storeinspect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:38:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: storeinspect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storeinspect-com/security/storeinspect-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Shopify
- Store Intelligence
- Data Analytics
---
