---
api_specs:
- filename: spicrawl-com-batch-api-openapi.yml
  format: yaml
  label: spicrawl-com Batch API
  slug: spicrawl-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-batch-api-openapi.yml
- filename: spicrawl-com-browser-api-openapi.yml
  format: yaml
  label: spicrawl-com Browser API
  slug: spicrawl-com-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-browser-api-openapi.yml
- filename: spicrawl-com-fleet-api-openapi.yml
  format: yaml
  label: spicrawl-com Fleet API
  slug: spicrawl-com-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-fleet-api-openapi.yml
- filename: spicrawl-com-health-api-openapi.yml
  format: yaml
  label: spicrawl-com Health API
  slug: spicrawl-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-health-api-openapi.yml
- filename: spicrawl-com-requests-api-openapi.yml
  format: yaml
  label: spicrawl-com Requests API
  slug: spicrawl-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-requests-api-openapi.yml
- filename: spicrawl-com-scrape-api-openapi.yml
  format: yaml
  label: spicrawl-com Scrape API
  slug: spicrawl-com-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-scrape-api-openapi.yml
- filename: spicrawl-com-sessions-api-openapi.yml
  format: yaml
  label: spicrawl-com Sessions API
  slug: spicrawl-com-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-sessions-api-openapi.yml
- filename: spicrawl-com-usage-api-openapi.yml
  format: yaml
  label: spicrawl-com Usage API
  slug: spicrawl-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicrawl-com/openapi/spicrawl-com-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spicrawl.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 16:01:03 2027 GMT
  host: spicrawl.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Dec 25 05:53:08 2026 GMT
  host: api.spicrawl.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: spicrawl-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spicrawl-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: spicrawl-com
provider_slug: spicrawl-com
slug: spicrawl-com-domain-security
source_filename: spicrawl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spicrawl.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 16:01:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.spicrawl.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 25 05:53:08 2026 GMT\n  hsts: null\ndomains:\n- domain: spicrawl.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spicrawl-com/security/spicrawl-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Web Scraping
- Data Extraction
- Automation
- Artificial Intelligence
---
