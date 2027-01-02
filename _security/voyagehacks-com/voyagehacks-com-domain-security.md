---
api_specs:
- filename: voyagehacks-com-a2a-api-openapi.yml
  format: yaml
  label: VoyageHacks A2a API
  slug: voyagehacks-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-a2a-api-openapi.yml
- filename: voyagehacks-com-destinations-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Destinations.json API
  slug: voyagehacks-com-destinations-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-destinations-json-api-openapi.yml
- filename: voyagehacks-com-gear-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Gear.json API
  slug: voyagehacks-com-gear-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-gear-json-api-openapi.yml
- filename: voyagehacks-com-index-json-api-openapi.yml
  format: yaml
  label: VoyageHacks Index.json API
  slug: voyagehacks-com-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-index-json-api-openapi.yml
- filename: voyagehacks-com-index-xml-api-openapi.yml
  format: yaml
  label: VoyageHacks Index.xml API
  slug: voyagehacks-com-index-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-index-xml-api-openapi.yml
- filename: voyagehacks-com-llms-full-txt-api-openapi.yml
  format: yaml
  label: VoyageHacks Llms Full.txt API
  slug: voyagehacks-com-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-llms-full-txt-api-openapi.yml
- filename: voyagehacks-com-llms-txt-api-openapi.yml
  format: yaml
  label: VoyageHacks Llms.txt API
  slug: voyagehacks-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-llms-txt-api-openapi.yml
- filename: voyagehacks-com-mcp-api-openapi.yml
  format: yaml
  label: VoyageHacks MCP API
  slug: voyagehacks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-mcp-api-openapi.yml
- filename: voyagehacks-com-sitemap-xml-api-openapi.yml
  format: yaml
  label: VoyageHacks Sitemap.xml API
  slug: voyagehacks-com-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-sitemap-xml-api-openapi.yml
- filename: voyagehacks-com-voyagehacks-read-only-content-api-api-openapi.yml
  format: yaml
  label: VoyageHacks VoyageHacks Read Only Content API
  slug: voyagehacks-com-voyagehacks-read-only-content-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyagehacks-com/openapi/voyagehacks-com-voyagehacks-read-only-content-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: voyagehacks.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: voyagehacks.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Feb 20 17:25:28 2027 GMT
  host: voyagehacks.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VoyageHacks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VoyageHacks, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: VoyageHacks
provider_slug: voyagehacks-com
slug: voyagehacks-com-domain-security
source_filename: voyagehacks-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: voyagehacks.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 17:25:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: voyagehacks.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: voyagehacks.com\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/voyagehacks-com/security/voyagehacks-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- Deals
- Flights
- Hotels
- Car Rentals
---
