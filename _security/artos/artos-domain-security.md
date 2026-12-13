---
api_specs:
- filename: artos-document-details-api-openapi.yml
  format: yaml
  label: Artos Document Details API
  slug: artos-document-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-details-api-openapi.yml
- filename: artos-document-sets-api-openapi.yml
  format: yaml
  label: Artos Document Sets API
  slug: artos-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-sets-api-openapi.yml
- filename: artos-documents-api-openapi.yml
  format: yaml
  label: Artos Documents API
  slug: artos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-documents-api-openapi.yml
- filename: artos-files-api-openapi.yml
  format: yaml
  label: Artos Files API
  slug: artos-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-files-api-openapi.yml
- filename: artos-outlines-api-openapi.yml
  format: yaml
  label: Artos Outlines API
  slug: artos-outlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-outlines-api-openapi.yml
- filename: artos-templates-api-openapi.yml
  format: yaml
  label: Artos Templates API
  slug: artos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-templates-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: artosai.com
  spf: true
hosts:
- cert_expires: Jan 22 13:42:25 2027 GMT
  host: www.artosai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Artos
provider_slug: artos
slug: artos-domain-security
source_filename: artos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.artosai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 13:42:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: artosai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artos/security/artos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Life Sciences
- Regulatory Writing
- Medical Writing
- Document Generation
- Artificial Intelligence
- Templates
---
