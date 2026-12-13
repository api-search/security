---
api_specs:
- filename: repuso-com-connection-api-openapi.yml
  format: yaml
  label: Repuso Connection API
  slug: repuso-com-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-connection-api-openapi.yml
- filename: repuso-com-profiles-api-openapi.yml
  format: yaml
  label: Repuso Profiles API
  slug: repuso-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-profiles-api-openapi.yml
- filename: repuso-com-properties-api-openapi.yml
  format: yaml
  label: Repuso Properties API
  slug: repuso-com-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-properties-api-openapi.yml
- filename: repuso-com-reports-api-openapi.yml
  format: yaml
  label: Repuso Reports API
  slug: repuso-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reports-api-openapi.yml
- filename: repuso-com-reviews-api-openapi.yml
  format: yaml
  label: Repuso Reviews API
  slug: repuso-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-reviews-api-openapi.yml
- filename: repuso-com-webhooks-api-openapi.yml
  format: yaml
  label: Repuso Webhooks API
  slug: repuso-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repuso-com/openapi/repuso-com-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: repuso.com
  spf: true
hosts:
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: repuso.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Repuso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Repuso, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Repuso
provider_slug: repuso-com
slug: repuso-com-domain-security
source_filename: repuso-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repuso.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: repuso.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repuso-com/security/repuso-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Reputation
- Reviews
- Widgets
---
