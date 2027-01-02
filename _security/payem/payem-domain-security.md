---
api_specs:
- filename: payem-ai-discovery-api-openapi.yml
  format: yaml
  label: Payem AI Discovery API
  slug: payem-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-ai-discovery-api-openapi.yml
- filename: payem-business-api-openapi.yml
  format: yaml
  label: Payem Business API
  slug: payem-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-business-api-openapi.yml
- filename: payem-categories-api-openapi.yml
  format: yaml
  label: Payem Categories API
  slug: payem-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-categories-api-openapi.yml
- filename: payem-faq-api-openapi.yml
  format: yaml
  label: Payem Faq API
  slug: payem-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-faq-api-openapi.yml
- filename: payem-qa-api-openapi.yml
  format: yaml
  label: Payem Qa API
  slug: payem-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-qa-api-openapi.yml
- filename: payem-search-api-openapi.yml
  format: yaml
  label: Payem Search API
  slug: payem-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-search-api-openapi.yml
- filename: payem-testimonials-api-openapi.yml
  format: yaml
  label: Payem Testimonials API
  slug: payem-testimonials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payem/openapi/payem-testimonials-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payem.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: llm-discovery-api.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 03:25:01 2027 GMT
  host: www.payem.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 05:07:29 2027 GMT
  host: api.llm-discovery-api.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Payem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payem, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Payem
provider_slug: payem
slug: payem-domain-security
source_filename: payem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.payem.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 03:25:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.llm-discovery-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 05:07:29 2027 GMT\n  hsts: null\ndomains:\n- domain: payem.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: llm-discovery-api.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payem/security/payem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Spend Management
- Procurement
- Accounts Payable
- Corporate Cards
- Expense Management
- Financial Operations
- Invoice Processing
- Fintech
- ERP Integration
---
