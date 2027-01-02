---
api_specs:
- filename: minhos-ai-bookings-api-openapi.yml
  format: yaml
  label: minhOS Bookings API
  slug: minhos-ai-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-bookings-api-openapi.yml
- filename: minhos-ai-brands-api-openapi.yml
  format: yaml
  label: minhOS Brands API
  slug: minhos-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-brands-api-openapi.yml
- filename: minhos-ai-quotes-api-openapi.yml
  format: yaml
  label: minhOS Quotes API
  slug: minhos-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-quotes-api-openapi.yml
- filename: minhos-ai-trips-api-openapi.yml
  format: yaml
  label: minhOS Trips API
  slug: minhos-ai-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minhos-ai/openapi/minhos-ai-trips-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: minhos.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: minhos.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 23:25:08 2027 GMT
  host: minhos.ai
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
name: minhOS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for minhOS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: minhOS
provider_slug: minhos-ai
slug: minhos-ai-domain-security
source_filename: minhos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: minhos.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:25:08 2027 GMT\n  hsts: false\ndomains:\n- domain: minhos.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: minhos.ai\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/minhos-ai/security/minhos-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Travel
- Booking
---
