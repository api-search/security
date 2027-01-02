---
api_specs:
- filename: aislesinventory-com-agent-api-openapi.yml
  format: yaml
  label: Aisles Inc. Agent API
  slug: aislesinventory-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-agent-api-openapi.yml
- filename: aislesinventory-com-jobs-api-openapi.yml
  format: yaml
  label: Aisles Inc. Jobs API
  slug: aislesinventory-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-jobs-api-openapi.yml
- filename: aislesinventory-com-sandbox-api-openapi.yml
  format: yaml
  label: Aisles Inc. Sandbox API
  slug: aislesinventory-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-sandbox-api-openapi.yml
- filename: aislesinventory-com-search-api-openapi.yml
  format: yaml
  label: Aisles Inc. Search API
  slug: aislesinventory-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aislesinventory-com/openapi/aislesinventory-com-search-api-openapi.yml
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
  domain: aislesinventory.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 23:55:10 2027 GMT
  host: aislesinventory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 04:32:58 2027 GMT
  host: sandbox.aislesinventory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aisles Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aisles Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aisles Inc.
provider_slug: aislesinventory-com
slug: aislesinventory-com-domain-security
source_filename: aislesinventory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aislesinventory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 23:55:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.aislesinventory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 04:32:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aislesinventory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aislesinventory-com/security/aislesinventory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Inventory
- Retail
- Stocks
- US
---
