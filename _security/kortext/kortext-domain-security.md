---
api_specs:
- filename: kortext-chat-api-openapi.yml
  format: yaml
  label: Kortext Chat API
  slug: kortext-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-chat-api-openapi.yml
- filename: kortext-content-api-openapi.yml
  format: yaml
  label: Kortext Content API
  slug: kortext-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-content-api-openapi.yml
- filename: kortext-health-checks-api-openapi.yml
  format: yaml
  label: Kortext Health Checks API
  slug: kortext-health-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-health-checks-api-openapi.yml
- filename: kortext-labs-api-openapi.yml
  format: yaml
  label: Kortext Labs API
  slug: kortext-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-labs-api-openapi.yml
- filename: kortext-podcast-api-openapi.yml
  format: yaml
  label: Kortext Podcast API
  slug: kortext-podcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-podcast-api-openapi.yml
- filename: kortext-quiz-api-openapi.yml
  format: yaml
  label: Kortext Quiz API
  slug: kortext-quiz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-quiz-api-openapi.yml
- filename: kortext-reading-list-api-openapi.yml
  format: yaml
  label: Kortext Reading List API
  slug: kortext-reading-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-reading-list-api-openapi.yml
- filename: kortext-test-api-openapi.yml
  format: yaml
  label: Kortext Test API
  slug: kortext-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortext/openapi/kortext-test-api-openapi.yml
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
  domain: kortext.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
hosts:
- cert_expires: Jan 26 12:49:43 2027 GMT
  host: kortext.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 06:21:17 2027 GMT
  host: vle.kortext.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 06:21:17 2027 GMT
  host: app.kortext.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kortext Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kortext, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kortext
provider_slug: kortext
slug: kortext-domain-security
source_filename: kortext-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kortext.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:49:43 2027 GMT\n  hsts: false\n- host: vle.kortext.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 06:21:17 2027 GMT\n  hsts: false\n- host: app.kortext.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 06:21:17 2027 GMT\n  hsts: false\ndomains:\n- domain: kortext.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kortext/security/kortext-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- EdTech
- Higher Education
- Digital Textbooks
- Learning Analytics
- Artificial Intelligence
- Content Delivery
- LTI
- Library
- Student Engagement
- Publishing
---
