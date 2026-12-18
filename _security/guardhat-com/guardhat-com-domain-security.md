---
api_specs:
- filename: guardhat-com-areas-api-api-openapi.yml
  format: yaml
  label: Guardhat Areas API
  slug: guardhat-com-areas-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-areas-api-api-openapi.yml
- filename: guardhat-com-auth-api-api-openapi.yml
  format: yaml
  label: Guardhat Auth API
  slug: guardhat-com-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-auth-api-api-openapi.yml
- filename: guardhat-com-forms-api-api-openapi.yml
  format: yaml
  label: Guardhat Forms API
  slug: guardhat-com-forms-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-forms-api-api-openapi.yml
- filename: guardhat-com-manufacturers-api-api-openapi.yml
  format: yaml
  label: Guardhat Manufacturers API
  slug: guardhat-com-manufacturers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-manufacturers-api-api-openapi.yml
- filename: guardhat-com-orgs-api-api-openapi.yml
  format: yaml
  label: Guardhat Orgs API
  slug: guardhat-com-orgs-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-orgs-api-api-openapi.yml
- filename: guardhat-com-permissions-api-api-openapi.yml
  format: yaml
  label: Guardhat Permissions API
  slug: guardhat-com-permissions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-permissions-api-api-openapi.yml
- filename: guardhat-com-product-models-api-api-openapi.yml
  format: yaml
  label: Guardhat Product Models API
  slug: guardhat-com-product-models-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-product-models-api-api-openapi.yml
- filename: guardhat-com-products-api-api-openapi.yml
  format: yaml
  label: Guardhat Products API
  slug: guardhat-com-products-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-products-api-api-openapi.yml
- filename: guardhat-com-roles-api-api-openapi.yml
  format: yaml
  label: Guardhat Roles API
  slug: guardhat-com-roles-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-roles-api-api-openapi.yml
- filename: guardhat-com-taxonomies-api-api-openapi.yml
  format: yaml
  label: Guardhat Taxonomies API
  slug: guardhat-com-taxonomies-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-taxonomies-api-api-openapi.yml
- filename: guardhat-com-users-api-api-openapi.yml
  format: yaml
  label: Guardhat Users API
  slug: guardhat-com-users-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guardhat-com/openapi/guardhat-com-users-api-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: guardhat.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: wesco.com
  spf: true
hosts:
- cert_expires: Feb 14 03:51:32 2027 GMT
  host: www.guardhat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: connectedsafety-demo.wesco.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Guardhat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Guardhat, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Guardhat
provider_slug: guardhat-com
slug: guardhat-com-domain-security
source_filename: guardhat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.guardhat.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:51:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: connectedsafety-demo.wesco.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: guardhat.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wesco.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/guardhat-com/security/guardhat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Industrial Safety
- Worker Safety
- Connected Worker
- Wearables
- Asset Tracking
- Gas Detection
- Industrial IoT
---
