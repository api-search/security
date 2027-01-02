---
api_specs:
- filename: litescrape-apple-api-openapi.yml
  format: yaml
  label: Litescrape Apple API
  slug: litescrape-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-apple-api-openapi.yml
- filename: litescrape-bing-api-openapi.yml
  format: yaml
  label: Litescrape Bing API
  slug: litescrape-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-bing-api-openapi.yml
- filename: litescrape-duckduckgo-api-openapi.yml
  format: yaml
  label: Litescrape Duckduckgo API
  slug: litescrape-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-duckduckgo-api-openapi.yml
- filename: litescrape-google-api-openapi.yml
  format: yaml
  label: Litescrape Google API
  slug: litescrape-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-google-api-openapi.yml
- filename: litescrape-tripadvisor-api-openapi.yml
  format: yaml
  label: Litescrape Tripadvisor API
  slug: litescrape-tripadvisor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-tripadvisor-api-openapi.yml
- filename: litescrape-yelp-api-openapi.yml
  format: yaml
  label: Litescrape Yelp API
  slug: litescrape-yelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-yelp-api-openapi.yml
- filename: litescrape-zeroclick-api-openapi.yml
  format: yaml
  label: Litescrape Zeroclick API
  slug: litescrape-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-zeroclick-api-openapi.yml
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
  domain: litescrape.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 04:52:52 2027 GMT
  host: litescrape.com
  hsts: null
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
- cert_expires: Feb 26 04:52:52 2027 GMT
  host: mcp.litescrape.com
  hsts: null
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
- cert_expires: Feb 26 04:52:52 2027 GMT
  host: api.litescrape.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Litescrape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Litescrape, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Litescrape
provider_slug: litescrape
slug: litescrape-domain-security
source_filename: litescrape-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: litescrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:52:52 2027 GMT\n  hsts: null\n- host: mcp.litescrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:52:52 2027 GMT\n  hsts: null\n- host: api.litescrape.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:52:52 2027 GMT\n  hsts: null\ndomains:\n- domain: litescrape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/litescrape/security/litescrape-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- SERP
- Web Scraping
- Search
- Google Maps
- Reviews
- Web Data
- MCP
---
