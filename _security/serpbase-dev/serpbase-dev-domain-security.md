---
api_specs:
- filename: serpbase-dev-ajio-api-openapi.yml
  format: yaml
  label: SerpBase Ajio API
  slug: serpbase-dev-ajio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ajio-api-openapi.yml
- filename: serpbase-dev-amazon-api-openapi.yml
  format: yaml
  label: SerpBase Amazon API
  slug: serpbase-dev-amazon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-amazon-api-openapi.yml
- filename: serpbase-dev-apple-api-openapi.yml
  format: yaml
  label: SerpBase Apple API
  slug: serpbase-dev-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-apple-api-openapi.yml
- filename: serpbase-dev-bing-api-openapi.yml
  format: yaml
  label: SerpBase Bing API
  slug: serpbase-dev-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-bing-api-openapi.yml
- filename: serpbase-dev-duckduckgo-api-openapi.yml
  format: yaml
  label: SerpBase Duckduckgo API
  slug: serpbase-dev-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-duckduckgo-api-openapi.yml
- filename: serpbase-dev-ebay-api-openapi.yml
  format: yaml
  label: SerpBase eBay API
  slug: serpbase-dev-ebay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-ebay-api-openapi.yml
- filename: serpbase-dev-flipkart-api-openapi.yml
  format: yaml
  label: SerpBase Flipkart API
  slug: serpbase-dev-flipkart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-flipkart-api-openapi.yml
- filename: serpbase-dev-google-api-openapi.yml
  format: yaml
  label: SerpBase Google API
  slug: serpbase-dev-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-google-api-openapi.yml
- filename: serpbase-dev-myntra-api-openapi.yml
  format: yaml
  label: SerpBase Myntra API
  slug: serpbase-dev-myntra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-myntra-api-openapi.yml
- filename: serpbase-dev-reddit-api-openapi.yml
  format: yaml
  label: SerpBase Reddit API
  slug: serpbase-dev-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-reddit-api-openapi.yml
- filename: serpbase-dev-tiktok-api-openapi.yml
  format: yaml
  label: SerpBase Tiktok API
  slug: serpbase-dev-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-tiktok-api-openapi.yml
- filename: serpbase-dev-walmart-api-openapi.yml
  format: yaml
  label: SerpBase Walmart API
  slug: serpbase-dev-walmart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-walmart-api-openapi.yml
- filename: serpbase-dev-web-api-openapi.yml
  format: yaml
  label: SerpBase Web API
  slug: serpbase-dev-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-web-api-openapi.yml
- filename: serpbase-dev-x-api-openapi.yml
  format: yaml
  label: SerpBase X API
  slug: serpbase-dev-x-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-x-api-openapi.yml
- filename: serpbase-dev-youtube-api-openapi.yml
  format: yaml
  label: SerpBase YouTube API
  slug: serpbase-dev-youtube-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-youtube-api-openapi.yml
- filename: serpbase-dev-zillow-api-openapi.yml
  format: yaml
  label: SerpBase Zillow API
  slug: serpbase-dev-zillow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serpbase-dev/openapi/serpbase-dev-zillow-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: serpbase.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 20:14:14 2027 GMT
  host: serpbase.dev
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
name: SerpBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SerpBase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SerpBase
provider_slug: serpbase-dev
slug: serpbase-dev-domain-security
source_filename: serpbase-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serpbase.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:14:14 2027 GMT\n  hsts: false\ndomains:\n- domain: serpbase.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serpbase-dev/security/serpbase-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SERP
- Google
- Data API
---
