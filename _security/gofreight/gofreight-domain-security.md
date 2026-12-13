---
api_specs:
- filename: gofreight-api-openapi-generated.yml
  format: yaml
  label: GoFreight api API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-api-openapi-generated.yml
- filename: gofreight-core-openapi-generated.yml
  format: yaml
  label: GoFreight core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-core-openapi-generated.yml
- filename: gofreight-webhooks-openapi-generated.yml
  format: yaml
  label: GoFreight webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gofreight/openapi/_ae-authored/gofreight-webhooks-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: gofreight.com
  spf: true
hosts:
- cert_expires: Jan 12 12:15:21 2027 GMT
  host: gofreight.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GoFreight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GoFreight, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GoFreight
provider_slug: gofreight
slug: gofreight-domain-security
source_filename: gofreight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gofreight.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 12:15:21 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gofreight.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gofreight/security/gofreight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Freight
- Logistics
- Software
- TMS
---
