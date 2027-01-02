---
api_specs:
- filename: stanki-chpu-ru-ai-changelog-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Changelog API
  slug: stanki-chpu-ru-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-changelog-api-openapi.yml
- filename: stanki-chpu-ru-ai-images-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Images API
  slug: stanki-chpu-ru-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-images-api-openapi.yml
- filename: stanki-chpu-ru-ai-meta-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Meta API
  slug: stanki-chpu-ru-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-meta-api-openapi.yml
- filename: stanki-chpu-ru-ai-todo-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Todo API
  slug: stanki-chpu-ru-ai-todo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-todo-api-openapi.yml
- filename: stanki-chpu-ru-ai-tools-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Ai Tools API
  slug: stanki-chpu-ru-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-ai-tools-api-openapi.yml
- filename: stanki-chpu-ru-faq-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Faq API
  slug: stanki-chpu-ru-faq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-faq-api-openapi.yml
- filename: stanki-chpu-ru-image-sitemap-xml-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Image Sitemap.xml API
  slug: stanki-chpu-ru-image-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-image-sitemap-xml-api-openapi.yml
- filename: stanki-chpu-ru-machine-info-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ Machine Info API
  slug: stanki-chpu-ru-machine-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-machine-info-api-openapi.yml
- filename: stanki-chpu-ru-mcp-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ MCP API
  slug: stanki-chpu-ru-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-mcp-api-openapi.yml
- filename: stanki-chpu-ru-well-known-api-openapi.yml
  format: yaml
  label: Станки ЧПУ от завода ТВАЙТ .well Known API
  slug: stanki-chpu-ru-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanki-chpu-ru/openapi/stanki-chpu-ru-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: stanki-chpu.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zavod-stanki.ru
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 18:33:54 2027 GMT
  host: stanki-chpu.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 12:30:59 2027 GMT
  host: zavod-stanki.ru
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Станки ЧПУ от завода ТВАЙТ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Станки ЧПУ от завода ТВАЙТ, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Станки ЧПУ от завода ТВАЙТ
provider_slug: stanki-chpu-ru
slug: stanki-chpu-ru-domain-security
source_filename: stanki-chpu-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stanki-chpu.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 18:33:54 2027 GMT\n  hsts: false\n- host: zavod-stanki.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 12:30:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stanki-chpu.ru\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zavod-stanki.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stanki-chpu-ru/security/stanki-chpu-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- CNC
- Manufacturing
- Machinery
- Russia
- Industrial
---
