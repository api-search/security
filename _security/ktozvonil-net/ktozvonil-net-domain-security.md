---
api_specs:
- filename: ktozvonil-net-auth-api-openapi.yml
  format: yaml
  label: Кто звонил? Auth API
  slug: ktozvonil-net-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktozvonil-net/openapi/ktozvonil-net-auth-api-openapi.yml
- filename: ktozvonil-net-feed-api-openapi.yml
  format: yaml
  label: Кто звонил? Feed API
  slug: ktozvonil-net-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktozvonil-net/openapi/ktozvonil-net-feed-api-openapi.yml
- filename: ktozvonil-net-numbers-api-openapi.yml
  format: yaml
  label: Кто звонил? Numbers API
  slug: ktozvonil-net-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktozvonil-net/openapi/ktozvonil-net-numbers-api-openapi.yml
- filename: ktozvonil-net-reviews-api-openapi.yml
  format: yaml
  label: Кто звонил? Reviews API
  slug: ktozvonil-net-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktozvonil-net/openapi/ktozvonil-net-reviews-api-openapi.yml
- filename: ktozvonil-net-user-api-openapi.yml
  format: yaml
  label: Кто звонил? User API
  slug: ktozvonil-net-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ktozvonil-net/openapi/ktozvonil-net-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ktozvonil.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 12:34:48 2027 GMT
  host: ktozvonil.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Кто звонил? Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Кто звонил?, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Кто звонил?
provider_slug: ktozvonil-net
slug: ktozvonil-net-domain-security
source_filename: ktozvonil-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ktozvonil.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 12:34:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ktozvonil.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ktozvonil-net/security/ktozvonil-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Telecommunications
- Spam Detection
- Community Reviews
- Russian
- Phone Number Lookup
---
