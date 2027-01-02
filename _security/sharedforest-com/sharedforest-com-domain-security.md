---
api_specs:
- filename: sharedforest-com-ask-api-openapi.yml
  format: yaml
  label: Shared Forest Ask API
  slug: sharedforest-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-ask-api-openapi.yml
- filename: sharedforest-com-chunks-api-openapi.yml
  format: yaml
  label: Shared Forest Chunks API
  slug: sharedforest-com-chunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-chunks-api-openapi.yml
- filename: sharedforest-com-forest-api-openapi.yml
  format: yaml
  label: Shared Forest Forest API
  slug: sharedforest-com-forest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-forest-api-openapi.yml
- filename: sharedforest-com-sponsorship-api-openapi.yml
  format: yaml
  label: Shared Forest Sponsorship API
  slug: sharedforest-com-sponsorship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-sponsorship-api-openapi.yml
- filename: sharedforest-com-visit-api-openapi.yml
  format: yaml
  label: Shared Forest Visit API
  slug: sharedforest-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-visit-api-openapi.yml
- filename: sharedforest-com-world-api-openapi.yml
  format: yaml
  label: Shared Forest World API
  slug: sharedforest-com-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-world-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sharedforest.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 18:49:24 2027 GMT
  host: sharedforest.com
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
name: Shared Forest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shared Forest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shared Forest
provider_slug: sharedforest-com
slug: sharedforest-com-domain-security
source_filename: sharedforest-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sharedforest.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:49:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sharedforest.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sharedforest-com/security/sharedforest-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Community
- Open Source
- Digital Forest
- Environmental
---
