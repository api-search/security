---
api_specs:
- filename: scrapeselect-com-alerts-api-openapi.yml
  format: yaml
  label: ScrapeSelect Alerts API
  slug: scrapeselect-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-alerts-api-openapi.yml
- filename: scrapeselect-com-catalog-api-openapi.yml
  format: yaml
  label: ScrapeSelect Catalog API
  slug: scrapeselect-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-catalog-api-openapi.yml
- filename: scrapeselect-com-changes-api-openapi.yml
  format: yaml
  label: ScrapeSelect Changes API
  slug: scrapeselect-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-changes-api-openapi.yml
- filename: scrapeselect-com-compare-api-openapi.yml
  format: yaml
  label: ScrapeSelect Compare API
  slug: scrapeselect-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-compare-api-openapi.yml
- filename: scrapeselect-com-estimate-api-openapi.yml
  format: yaml
  label: ScrapeSelect Estimate API
  slug: scrapeselect-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-estimate-api-openapi.yml
- filename: scrapeselect-com-meta-api-openapi.yml
  format: yaml
  label: ScrapeSelect Meta API
  slug: scrapeselect-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-meta-api-openapi.yml
- filename: scrapeselect-com-recommend-api-openapi.yml
  format: yaml
  label: ScrapeSelect Recommend API
  slug: scrapeselect-com-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-recommend-api-openapi.yml
- filename: scrapeselect-com-text-api-openapi.yml
  format: yaml
  label: ScrapeSelect Text API
  slug: scrapeselect-com-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scrapeselect-com/openapi/scrapeselect-com-text-api-openapi.yml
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
  domain: scrapeselect.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 16:52:05 2027 GMT
  host: scrapeselect.com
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
name: ScrapeSelect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScrapeSelect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ScrapeSelect
provider_slug: scrapeselect-com
slug: scrapeselect-com-domain-security
source_filename: scrapeselect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scrapeselect.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:52:05 2027 GMT\n  hsts: false\ndomains:\n- domain: scrapeselect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scrapeselect-com/security/scrapeselect-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Web Scraping
- Infrastructure
---
