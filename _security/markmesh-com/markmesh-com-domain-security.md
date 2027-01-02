---
api_specs:
- filename: markmesh-com-clients-api-openapi.yml
  format: yaml
  label: MarkMesh Clients API
  slug: markmesh-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-clients-api-openapi.yml
- filename: markmesh-com-filing-watches-api-openapi.yml
  format: yaml
  label: MarkMesh Filing watches API
  slug: markmesh-com-filing-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-filing-watches-api-openapi.yml
- filename: markmesh-com-filings-api-openapi.yml
  format: yaml
  label: MarkMesh Filings API
  slug: markmesh-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-filings-api-openapi.yml
- filename: markmesh-com-membership-api-openapi.yml
  format: yaml
  label: MarkMesh Membership API
  slug: markmesh-com-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-membership-api-openapi.yml
- filename: markmesh-com-organisation-api-openapi.yml
  format: yaml
  label: MarkMesh Organisation API
  slug: markmesh-com-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-organisation-api-openapi.yml
- filename: markmesh-com-other-api-openapi.yml
  format: yaml
  label: MarkMesh Other API
  slug: markmesh-com-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-other-api-openapi.yml
- filename: markmesh-com-partner-api-openapi.yml
  format: yaml
  label: MarkMesh Partner API
  slug: markmesh-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-partner-api-openapi.yml
- filename: markmesh-com-reference-api-openapi.yml
  format: yaml
  label: MarkMesh Reference API
  slug: markmesh-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-reference-api-openapi.yml
- filename: markmesh-com-search-api-openapi.yml
  format: yaml
  label: MarkMesh Search API
  slug: markmesh-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-search-api-openapi.yml
- filename: markmesh-com-system-api-openapi.yml
  format: yaml
  label: MarkMesh System API
  slug: markmesh-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-system-api-openapi.yml
- filename: markmesh-com-trademarks-api-openapi.yml
  format: yaml
  label: MarkMesh Trademarks API
  slug: markmesh-com-trademarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/markmesh-com/openapi/markmesh-com-trademarks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: markmesh.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 17:05:57 2027 GMT
  host: markmesh.com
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
- cert_expires: Feb 12 17:05:57 2027 GMT
  host: api.markmesh.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MarkMesh Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarkMesh, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MarkMesh
provider_slug: markmesh-com
slug: markmesh-com-domain-security
source_filename: markmesh-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: markmesh.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:05:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.markmesh.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 17:05:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: markmesh.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/markmesh-com/security/markmesh-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Trademark Search
- Portfolio Monitoring
- Law Firm Tools
---
