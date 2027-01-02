---
api_specs:
- filename: garchi-co-uk-categories-api-openapi.yml
  format: yaml
  label: Garchi CMS Categories API
  slug: garchi-co-uk-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-categories-api-openapi.yml
- filename: garchi-co-uk-category-api-openapi.yml
  format: yaml
  label: Garchi CMS Category API
  slug: garchi-co-uk-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-category-api-openapi.yml
- filename: garchi-co-uk-compound-query-api-openapi.yml
  format: yaml
  label: Garchi CMS Compound Query API
  slug: garchi-co-uk-compound-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-compound-query-api-openapi.yml
- filename: garchi-co-uk-delete-api-openapi.yml
  format: yaml
  label: Garchi CMS Delete API
  slug: garchi-co-uk-delete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-delete-api-openapi.yml
- filename: garchi-co-uk-item-api-openapi.yml
  format: yaml
  label: Garchi CMS Item API
  slug: garchi-co-uk-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-item-api-openapi.yml
- filename: garchi-co-uk-item-meta-api-openapi.yml
  format: yaml
  label: Garchi CMS Item Meta API
  slug: garchi-co-uk-item-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-item-meta-api-openapi.yml
- filename: garchi-co-uk-items-api-openapi.yml
  format: yaml
  label: Garchi CMS Items API
  slug: garchi-co-uk-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-items-api-openapi.yml
- filename: garchi-co-uk-manage-reaction-api-openapi.yml
  format: yaml
  label: Garchi CMS Manage Reaction API
  slug: garchi-co-uk-manage-reaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-manage-reaction-api-openapi.yml
- filename: garchi-co-uk-page-api-openapi.yml
  format: yaml
  label: Garchi CMS Page API
  slug: garchi-co-uk-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-page-api-openapi.yml
- filename: garchi-co-uk-reviews-api-openapi.yml
  format: yaml
  label: Garchi CMS Reviews API
  slug: garchi-co-uk-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-reviews-api-openapi.yml
- filename: garchi-co-uk-section-template-api-openapi.yml
  format: yaml
  label: Garchi CMS Section Template API
  slug: garchi-co-uk-section-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-section-template-api-openapi.yml
- filename: garchi-co-uk-space-api-openapi.yml
  format: yaml
  label: Garchi CMS Space API
  slug: garchi-co-uk-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-space-api-openapi.yml
- filename: garchi-co-uk-spaces-api-openapi.yml
  format: yaml
  label: Garchi CMS Spaces API
  slug: garchi-co-uk-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-spaces-api-openapi.yml
- filename: garchi-co-uk-update-api-openapi.yml
  format: yaml
  label: Garchi CMS Update API
  slug: garchi-co-uk-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/garchi-co-uk/openapi/garchi-co-uk-update-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: garchi.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 21 23:59:59 2027 GMT
  host: garchi.co.uk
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
name: Garchi CMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Garchi CMS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Garchi CMS
provider_slug: garchi-co-uk
slug: garchi-co-uk-domain-security
source_filename: garchi-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: garchi.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: garchi.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/garchi-co-uk/security/garchi-co-uk-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- CMS
- Content Management
- Headless CMS
- Marketing
- Digital Publishing
---
