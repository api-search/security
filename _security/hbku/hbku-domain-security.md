---
api_specs:
- filename: hbku-arabic-nlp-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Arabic NLP API
  slug: hbku-arabic-nlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-arabic-nlp-api-openapi.yml
- filename: hbku-audio-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Audio API
  slug: hbku-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-audio-api-openapi.yml
- filename: hbku-images-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Images API
  slug: hbku-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-images-api-openapi.yml
- filename: hbku-models-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Models API
  slug: hbku-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-models-api-openapi.yml
- filename: hbku-moderations-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Moderations API
  slug: hbku-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-moderations-api-openapi.yml
- filename: hbku-poems-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Poems API
  slug: hbku-poems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-poems-api-openapi.yml
- filename: hbku-tokens-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Tokens API
  slug: hbku-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-tokens-api-openapi.yml
- filename: hbku-translations-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Translations API
  slug: hbku-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-translations-api-openapi.yml
- filename: hbku-sadiq-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Sadiq API
  slug: hbku-sadiq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-sadiq-api-openapi.yml
- filename: hbku-chat-completions-api-openapi.yml
  format: yaml
  label: Hamad Bin Khalifa University Chat Completions API
  slug: hbku-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hbku/openapi/hbku-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hbku.edu.qa
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - ahrefs
  - apple
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Mar 15 12:58:38 2027 GMT
  host: www.hbku.edu.qa
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 19:34:53 2027 GMT
  host: elmi.hbku.edu.qa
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
- cert_expires: Mar 24 11:46:17 2027 GMT
  host: catalog.hbku.edu.qa
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Hamad Bin Khalifa University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hamad Bin Khalifa University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hamad Bin Khalifa University
provider_slug: hbku
slug: hbku-domain-security
source_filename: hbku-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hbku.edu.qa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:58:38 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: elmi.hbku.edu.qa\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 19:34:53 2027 GMT\n  hsts: null\n- host: catalog.hbku.edu.qa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 11:46:17 2027 GMT\n  hsts: false\ndomains:\n- domain: hbku.edu.qa\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - ahrefs\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hbku/security/hbku-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Qatar
- Middle East
- Artificial Intelligence
- LLM
- Natural Language Processing
- Arabic
- Research Computing
- Research Data
- Course Catalog
- Repository
- Open Access
---
