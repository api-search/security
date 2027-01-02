---
api_specs:
- filename: powderfi-com-accounts-api-openapi.yml
  format: yaml
  label: Powder /accounts API
  slug: powderfi-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-accounts-api-openapi.yml
- filename: powderfi-com-configure-webhook-api-openapi.yml
  format: yaml
  label: Powder /configure Webhook API
  slug: powderfi-com-configure-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-configure-webhook-api-openapi.yml
- filename: powderfi-com-file-uploads-api-openapi.yml
  format: yaml
  label: Powder /file Uploads API
  slug: powderfi-com-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-api-openapi.yml
- filename: powderfi-com-file-uploads-id-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id} API
  slug: powderfi-com-file-uploads-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-api-openapi.yml
- filename: powderfi-com-file-uploads-id-data-api-openapi.yml
  format: yaml
  label: Powder /file Uploads/{id}/data API
  slug: powderfi-com-file-uploads-id-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powderfi-com/openapi/powderfi-com-file-uploads-id-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: powderfi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: www.powderfi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Powder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Powder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Powder
provider_slug: powderfi-com
slug: powderfi-com-domain-security
source_filename: powderfi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.powderfi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: powderfi.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/powderfi-com/security/powderfi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Document AI
- Data Extraction
- Wealth Management
- Financial Services
- Fintech
- Compliance
- Artificial Intelligence
---
