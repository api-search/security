---
api_specs:
- filename: gmapsleadfinder-com-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Jobs API
  slug: gmapsleadfinder-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-jobs-api-openapi.yml
- filename: gmapsleadfinder-com-mcp-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder MCP API
  slug: gmapsleadfinder-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-mcp-api-openapi.yml
- filename: gmapsleadfinder-com-me-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Me API
  slug: gmapsleadfinder-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-me-api-openapi.yml
- filename: gmapsleadfinder-com-photo-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Photo Jobs API
  slug: gmapsleadfinder-com-photo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-photo-jobs-api-openapi.yml
- filename: gmapsleadfinder-com-review-jobs-api-openapi.yml
  format: yaml
  label: GMaps Lead Finder Review Jobs API
  slug: gmapsleadfinder-com-review-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsleadfinder-com/openapi/gmapsleadfinder-com-review-jobs-api-openapi.yml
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
  domain: gmapsleadfinder.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 02:58:20 2027 GMT
  host: gmapsleadfinder.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GMaps Lead Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GMaps Lead Finder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GMaps Lead Finder
provider_slug: gmapsleadfinder-com
slug: gmapsleadfinder-com-domain-security
source_filename: gmapsleadfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gmapsleadfinder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:58:20 2027 GMT\n  hsts: false\ndomains:\n- domain: gmapsleadfinder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gmapsleadfinder-com/security/gmapsleadfinder-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Maps Scraper
- Data Enrichment
---
