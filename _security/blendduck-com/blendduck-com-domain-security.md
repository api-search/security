---
api_specs:
- filename: blendduck-com-analytics-api-openapi.yml
  format: yaml
  label: BlendDuck Analytics API
  slug: blendduck-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-analytics-api-openapi.yml
- filename: blendduck-com-channels-api-openapi.yml
  format: yaml
  label: BlendDuck Channels API
  slug: blendduck-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-channels-api-openapi.yml
- filename: blendduck-com-media-api-openapi.yml
  format: yaml
  label: BlendDuck Media API
  slug: blendduck-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-media-api-openapi.yml
- filename: blendduck-com-posts-api-openapi.yml
  format: yaml
  label: BlendDuck Posts API
  slug: blendduck-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-posts-api-openapi.yml
- filename: blendduck-com-providers-api-openapi.yml
  format: yaml
  label: BlendDuck Providers API
  slug: blendduck-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-providers-api-openapi.yml
- filename: blendduck-com-tenant-api-openapi.yml
  format: yaml
  label: BlendDuck Tenant API
  slug: blendduck-com-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-tenant-api-openapi.yml
- filename: blendduck-com-webhooks-api-openapi.yml
  format: yaml
  label: BlendDuck Webhooks API
  slug: blendduck-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blendduck-com/openapi/blendduck-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: blendduck.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar  9 18:16:35 2027 GMT
  host: blendduck.com
  hsts: false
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
name: BlendDuck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BlendDuck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: BlendDuck
provider_slug: blendduck-com
slug: blendduck-com-domain-security
source_filename: blendduck-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blendduck.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:16:35 2027 GMT\n  hsts: false\ndomains:\n- domain: blendduck.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blendduck-com/security/blendduck-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Social
- Collaboration
- Artificial Intelligence
- Branding
- Marketing
- Company
---
