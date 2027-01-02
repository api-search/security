---
api_specs:
- filename: tradepilotusa-com-business-api-openapi.yml
  format: yaml
  label: TradepilotUSA Business API
  slug: tradepilotusa-com-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-business-api-openapi.yml
- filename: tradepilotusa-com-content-api-openapi.yml
  format: yaml
  label: TradepilotUSA Content API
  slug: tradepilotusa-com-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-content-api-openapi.yml
- filename: tradepilotusa-com-data-tools-api-openapi.yml
  format: yaml
  label: TradepilotUSA Data Tools API
  slug: tradepilotusa-com-data-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-data-tools-api-openapi.yml
- filename: tradepilotusa-com-documents-api-openapi.yml
  format: yaml
  label: TradepilotUSA Documents API
  slug: tradepilotusa-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-documents-api-openapi.yml
- filename: tradepilotusa-com-doorplace-api-openapi.yml
  format: yaml
  label: TradepilotUSA Doorplace API
  slug: tradepilotusa-com-doorplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-doorplace-api-openapi.yml
- filename: tradepilotusa-com-sales-api-openapi.yml
  format: yaml
  label: TradepilotUSA Sales API
  slug: tradepilotusa-com-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-sales-api-openapi.yml
- filename: tradepilotusa-com-seo-api-openapi.yml
  format: yaml
  label: TradepilotUSA Seo API
  slug: tradepilotusa-com-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradepilotusa-com/openapi/tradepilotusa-com-seo-api-openapi.yml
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
  domain: tradepilotusa.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 17:11:10 2027 GMT
  host: www.tradepilotusa.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TradepilotUSA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradepilotUSA, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TradepilotUSA
provider_slug: tradepilotusa-com
slug: tradepilotusa-com-domain-security
source_filename: tradepilotusa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tradepilotusa.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 17:11:10 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: tradepilotusa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradepilotusa-com/security/tradepilotusa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Business Operations
- CRM
- Automation
- Artificial Intelligence
---
