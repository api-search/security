---
api_specs:
- filename: goformz-files-api-openapi.yml
  format: yaml
  label: GoFormz Files API
  slug: goformz-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-files-api-openapi.yml
- filename: goformz-formz-api-openapi.yml
  format: yaml
  label: GoFormz Formz API
  slug: goformz-formz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-formz-api-openapi.yml
- filename: goformz-groups-api-openapi.yml
  format: yaml
  label: GoFormz Groups API
  slug: goformz-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-groups-api-openapi.yml
- filename: goformz-queue-api-openapi.yml
  format: yaml
  label: GoFormz Queue API
  slug: goformz-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-queue-api-openapi.yml
- filename: goformz-templates-api-openapi.yml
  format: yaml
  label: GoFormz Templates API
  slug: goformz-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-templates-api-openapi.yml
- filename: goformz-users-api-openapi.yml
  format: yaml
  label: GoFormz Users API
  slug: goformz-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-users-api-openapi.yml
- filename: goformz-webhooks-api-openapi.yml
  format: yaml
  label: GoFormz Webhooks API
  slug: goformz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-webhooks-api-openapi.yml
- filename: goformz-data-sources-api-openapi.yml
  format: yaml
  label: GoFormz Data Sources API
  slug: goformz-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-data-sources-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: goformz.com
  spf: true
hosts:
- cert_expires: Jan 25 23:59:59 2027 GMT
  host: www.goformz.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoFormz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoFormz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GoFormz
provider_slug: goformz
slug: goformz-domain-security
source_filename: goformz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.goformz.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: goformz.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goformz/security/goformz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mobile Forms
- Field Data
- Enterprise Software
- Automation
- Compliance
---
