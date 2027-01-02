---
api_specs:
- filename: avatrix-io-arquivos-api-openapi.yml
  format: yaml
  label: Avatrix Arquivos API
  slug: avatrix-io-arquivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-arquivos-api-openapi.yml
- filename: avatrix-io-audio-api-openapi.yml
  format: yaml
  label: Avatrix Áudio API
  slug: avatrix-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-audio-api-openapi.yml
- filename: avatrix-io-catalogo-api-openapi.yml
  format: yaml
  label: Avatrix Catálogo API
  slug: avatrix-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-catalogo-api-openapi.yml
- filename: avatrix-io-chat-api-openapi.yml
  format: yaml
  label: Avatrix Chat API
  slug: avatrix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-chat-api-openapi.yml
- filename: avatrix-io-imagem-api-openapi.yml
  format: yaml
  label: Avatrix Imagem API
  slug: avatrix-io-imagem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-imagem-api-openapi.yml
- filename: avatrix-io-influencers-api-openapi.yml
  format: yaml
  label: Avatrix Influencers API
  slug: avatrix-io-influencers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-influencers-api-openapi.yml
- filename: avatrix-io-leitura-api-openapi.yml
  format: yaml
  label: Avatrix Leitura API
  slug: avatrix-io-leitura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-leitura-api-openapi.yml
- filename: avatrix-io-pagamentos-api-openapi.yml
  format: yaml
  label: Avatrix Pagamentos API
  slug: avatrix-io-pagamentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-pagamentos-api-openapi.yml
- filename: avatrix-io-paginas-api-openapi.yml
  format: yaml
  label: Avatrix Páginas API
  slug: avatrix-io-paginas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-paginas-api-openapi.yml
- filename: avatrix-io-piloto-api-openapi.yml
  format: yaml
  label: Avatrix Piloto API
  slug: avatrix-io-piloto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-piloto-api-openapi.yml
- filename: avatrix-io-social-api-openapi.yml
  format: yaml
  label: Avatrix Social API
  slug: avatrix-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-social-api-openapi.yml
- filename: avatrix-io-studio-api-openapi.yml
  format: yaml
  label: Avatrix Studio API
  slug: avatrix-io-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-studio-api-openapi.yml
- filename: avatrix-io-tokens-api-openapi.yml
  format: yaml
  label: Avatrix Tokens API
  slug: avatrix-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-tokens-api-openapi.yml
- filename: avatrix-io-util-api-openapi.yml
  format: yaml
  label: Avatrix Util API
  slug: avatrix-io-util-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-util-api-openapi.yml
- filename: avatrix-io-video-api-openapi.yml
  format: yaml
  label: Avatrix Vídeo API
  slug: avatrix-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-video-api-openapi.yml
- filename: avatrix-io-vozes-api-openapi.yml
  format: yaml
  label: Avatrix Vozes API
  slug: avatrix-io-vozes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-vozes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: avatrix.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 06:34:48 2027 GMT
  host: avatrix.io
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
name: Avatrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avatrix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Avatrix
provider_slug: avatrix-io
slug: avatrix-io-domain-security
source_filename: avatrix-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: avatrix.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:34:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: avatrix.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avatrix-io/security/avatrix-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Generative AI
- AI Influencers
- Image Generation
- Video Generation
- Voice
- Text-to-Speech
- UGC
- Social Media
- MCP
- Brazil
---
