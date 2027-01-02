---
api_specs:
- filename: pterodactyl-admin-api-openapi.yml
  format: yaml
  label: Pterodactyl Admin API
  slug: pterodactyl-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-admin-api-openapi.yml
- filename: pterodactyl-application-api-openapi.yml
  format: yaml
  label: Pterodactyl Application API
  slug: pterodactyl-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-application-api-openapi.yml
- filename: pterodactyl-client-api-openapi.yml
  format: yaml
  label: Pterodactyl Client API
  slug: pterodactyl-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-client-api-openapi.yml
- filename: pterodactyl-gpg-api-openapi.yml
  format: yaml
  label: Pterodactyl Gpg API
  slug: pterodactyl-gpg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-gpg-api-openapi.yml
- filename: pterodactyl-installer-api-openapi.yml
  format: yaml
  label: Pterodactyl Installer API
  slug: pterodactyl-installer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-installer-api-openapi.yml
- filename: pterodactyl-pterodactyl-api-api-openapi.yml
  format: yaml
  label: Pterodactyl Pterodactyl API
  slug: pterodactyl-pterodactyl-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-pterodactyl-api-api-openapi.yml
- filename: pterodactyl-pterodactyl-api-openapi.yml
  format: yaml
  label: Pterodactyl Pterodactyl API
  slug: pterodactyl-pterodactyl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-pterodactyl-api-openapi.yml
- filename: pterodactyl-setup-22-api-openapi.yml
  format: yaml
  label: Pterodactyl Setup 22 API
  slug: pterodactyl-setup-22-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pterodactyl/openapi/pterodactyl-setup-22-api-openapi.yml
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
  dnssec_validated: true
  domain: pterodactyl.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 16:02:52 2027 GMT
  host: pterodactyl.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - http/1.1
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 18:35:19 2027 GMT
  host: docs.pterodactyl.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pterodactyl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pterodactyl, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Pterodactyl
provider_slug: pterodactyl
slug: pterodactyl-domain-security
source_filename: pterodactyl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pterodactyl.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - http/1.1\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:02:52 2027 GMT\n  hsts: false\n- host: docs.pterodactyl.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 18:35:19 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: pterodactyl.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pterodactyl/security/pterodactyl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Game Server
- Open Source
- Docker
---
