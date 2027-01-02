---
api_specs:
- filename: ragjur-ai-alertas-api-openapi.yml
  format: yaml
  label: RAGJur Alertas API
  slug: ragjur-ai-alertas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-alertas-api-openapi.yml
- filename: ragjur-ai-busca-api-openapi.yml
  format: yaml
  label: RAGJur Busca API
  slug: ragjur-ai-busca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-busca-api-openapi.yml
- filename: ragjur-ai-classifica-o-api-openapi.yml
  format: yaml
  label: RAGJur Classificação API
  slug: ragjur-ai-classifica-o-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-classifica-o-api-openapi.yml
- filename: ragjur-ai-djen-api-openapi.yml
  format: yaml
  label: RAGJur DJEN API
  slug: ragjur-ai-djen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-djen-api-openapi.yml
- filename: ragjur-ai-ia-api-openapi.yml
  format: yaml
  label: RAGJur IA API
  slug: ragjur-ai-ia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-ia-api-openapi.yml
- filename: ragjur-ai-jurimetria-api-openapi.yml
  format: yaml
  label: RAGJur Jurimetria API
  slug: ragjur-ai-jurimetria-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-jurimetria-api-openapi.yml
- filename: ragjur-ai-sistema-api-openapi.yml
  format: yaml
  label: RAGJur Sistema API
  slug: ragjur-ai-sistema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragjur-ai/openapi/ragjur-ai-sistema-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ragjur.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ragjur.com.br
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 12:53:03 2027 GMT
  host: ragjur.ai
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
- cert_expires: Mar  2 12:53:03 2027 GMT
  host: api.ragjur.ai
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
- host: api.ragjur.com.br
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RAGJur Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RAGJur, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RAGJur
provider_slug: ragjur-ai
slug: ragjur-ai-domain-security
source_filename: ragjur-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ragjur.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:53:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ragjur.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:53:03 2027 GMT\n  hsts: null\n- host: api.ragjur.com.br\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ragjur.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild\
  \ \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ragjur.com.br\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ragjur-ai/security/ragjur-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Legal Tech
- Artificial Intelligence
- Search
- Brazil
- Jurimetria
---
