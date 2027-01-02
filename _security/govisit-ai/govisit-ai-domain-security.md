---
api_specs:
- filename: govisit-ai-activities-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Activities API
  slug: govisit-ai-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-activities-api-openapi.yml
- filename: govisit-ai-blog-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Blog API
  slug: govisit-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-blog-api-openapi.yml
- filename: govisit-ai-categories-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Categories API
  slug: govisit-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-categories-api-openapi.yml
- filename: govisit-ai-collections-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Collections API
  slug: govisit-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-collections-api-openapi.yml
- filename: govisit-ai-commerce-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Commerce API
  slug: govisit-ai-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-commerce-api-openapi.yml
- filename: govisit-ai-destinations-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Destinations API
  slug: govisit-ai-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-destinations-api-openapi.yml
- filename: govisit-ai-documentation-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Documentation API
  slug: govisit-ai-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-documentation-api-openapi.yml
- filename: govisit-ai-places-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Places API
  slug: govisit-ai-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-places-api-openapi.yml
- filename: govisit-ai-statistics-api-openapi.yml
  format: yaml
  label: GoVisit AI (InHotel) Statistics API
  slug: govisit-ai-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/govisit-ai/openapi/govisit-ai-statistics-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: govisit.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: govisit.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 09:56:16 2027 GMT
  host: govisit.ai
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
name: GoVisit AI (InHotel) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoVisit AI (InHotel), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: GoVisit AI (InHotel)
provider_slug: govisit-ai
slug: govisit-ai-domain-security
source_filename: govisit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: govisit.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:56:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: govisit.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: govisit.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/govisit-ai/security/govisit-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hospitality
- Travel
- AI Discovery
- MCP
- Agent Skills
- Places
---
