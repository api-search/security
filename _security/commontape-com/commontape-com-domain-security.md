---
api_specs:
- filename: commontape-com-book-api-openapi.yml
  format: yaml
  label: CommonTape Book API
  slug: commontape-com-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-book-api-openapi.yml
- filename: commontape-com-cancel-api-openapi.yml
  format: yaml
  label: CommonTape Cancel API
  slug: commontape-com-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-cancel-api-openapi.yml
- filename: commontape-com-discover-api-openapi.yml
  format: yaml
  label: CommonTape Discover API
  slug: commontape-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-discover-api-openapi.yml
- filename: commontape-com-hold-api-openapi.yml
  format: yaml
  label: CommonTape Hold API
  slug: commontape-com-hold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-hold-api-openapi.yml
- filename: commontape-com-keys-api-openapi.yml
  format: yaml
  label: CommonTape Keys API
  slug: commontape-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-keys-api-openapi.yml
- filename: commontape-com-modify-api-openapi.yml
  format: yaml
  label: CommonTape Modify API
  slug: commontape-com-modify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-modify-api-openapi.yml
- filename: commontape-com-quote-api-openapi.yml
  format: yaml
  label: CommonTape Quote API
  slug: commontape-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-quote-api-openapi.yml
- filename: commontape-com-search-api-openapi.yml
  format: yaml
  label: CommonTape Search API
  slug: commontape-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-search-api-openapi.yml
- filename: commontape-com-status-api-openapi.yml
  format: yaml
  label: CommonTape Status API
  slug: commontape-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-status-api-openapi.yml
- filename: commontape-com-taxonomy-api-openapi.yml
  format: yaml
  label: CommonTape Taxonomy API
  slug: commontape-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commontape-com/openapi/commontape-com-taxonomy-api-openapi.yml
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
  domain: commontape.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 24 20:57:03 2027 GMT
  host: commontape.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CommonTape Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CommonTape, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CommonTape
provider_slug: commontape-com
slug: commontape-com-domain-security
source_filename: commontape-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: commontape.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 20:57:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: commontape.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commontape-com/security/commontape-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Booking
- Home Services
- House Cleaning
- MCP
- Marketplace
- Scheduling
---
