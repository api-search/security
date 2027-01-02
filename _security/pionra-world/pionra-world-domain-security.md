---
api_specs:
- filename: pionra-world-ai-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL AI API
  slug: pionra-world-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-ai-api-openapi.yml
- filename: pionra-world-auth-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Auth API
  slug: pionra-world-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-auth-api-openapi.yml
- filename: pionra-world-businesses-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Businesses API
  slug: pionra-world-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-businesses-api-openapi.yml
- filename: pionra-world-cities-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Cities API
  slug: pionra-world-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-cities-api-openapi.yml
- filename: pionra-world-comments-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Comments API
  slug: pionra-world-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-comments-api-openapi.yml
- filename: pionra-world-conversations-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Conversations API
  slug: pionra-world-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-conversations-api-openapi.yml
- filename: pionra-world-countries-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Countries API
  slug: pionra-world-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-countries-api-openapi.yml
- filename: pionra-world-events-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Events API
  slug: pionra-world-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-events-api-openapi.yml
- filename: pionra-world-housing-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Housing API
  slug: pionra-world-housing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-housing-api-openapi.yml
- filename: pionra-world-jobs-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Jobs API
  slug: pionra-world-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-jobs-api-openapi.yml
- filename: pionra-world-marketplace-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Marketplace API
  slug: pionra-world-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-marketplace-api-openapi.yml
- filename: pionra-world-me-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Me API
  slug: pionra-world-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-me-api-openapi.yml
- filename: pionra-world-notifications-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Notifications API
  slug: pionra-world-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-notifications-api-openapi.yml
- filename: pionra-world-posts-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Posts API
  slug: pionra-world-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-posts-api-openapi.yml
- filename: pionra-world-push-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Push API
  slug: pionra-world-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-push-api-openapi.yml
- filename: pionra-world-uploads-api-openapi.yml
  format: yaml
  label: SMART GADGET HOME SARL Uploads API
  slug: pionra-world-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pionra-world/openapi/pionra-world-uploads-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pionra.world
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 07:35:01 2027 GMT
  host: pionra.world
  hsts: true
  hsts_max_age: 63072000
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
name: SMART GADGET HOME SARL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SMART GADGET HOME SARL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SMART GADGET HOME SARL
provider_slug: pionra-world
slug: pionra-world-domain-security
source_filename: pionra-world-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pionra.world\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:35:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pionra.world\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pionra-world/security/pionra-world-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Community
- Guides
- France
- Multilingual
---
