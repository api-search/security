---
api_specs:
- filename: zertidox-com-account-api-openapi.yml
  format: yaml
  label: Zertidox Account API
  slug: zertidox-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-account-api-openapi.yml
- filename: zertidox-com-catalog-api-openapi.yml
  format: yaml
  label: Zertidox Catalog API
  slug: zertidox-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-catalog-api-openapi.yml
- filename: zertidox-com-requests-api-openapi.yml
  format: yaml
  label: Zertidox Requests API
  slug: zertidox-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-requests-api-openapi.yml
- filename: zertidox-com-webhooks-api-openapi.yml
  format: yaml
  label: Zertidox Webhooks API
  slug: zertidox-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zertidox-com/openapi/zertidox-com-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zertidox.com
  spf: true
hosts:
- cert_expires: Jan 28 01:47:44 2027 GMT
  host: zertidox.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zertidox Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zertidox, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zertidox
provider_slug: zertidox-com
slug: zertidox-com-domain-security
source_filename: zertidox-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zertidox.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 01:47:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zertidox.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zertidox-com/security/zertidox-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Certificates
- Legal Tech
- Spain
- Artificial Intelligence
---
