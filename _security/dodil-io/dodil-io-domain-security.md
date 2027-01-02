---
api_specs:
- filename: dodil-io-ignite-openapi-generated.yml
  format: yaml
  label: Dodil Ignite API
  slug: ignite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-ignite-openapi-generated.yml
- filename: dodil-io-scriptum-openapi-generated.yml
  format: yaml
  label: Dodil Scriptum API
  slug: scriptum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-scriptum-openapi-generated.yml
- filename: dodil-io-k3-openapi-generated.yml
  format: yaml
  label: Dodil DataK3 API
  slug: k3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-k3-openapi-generated.yml
- filename: dodil-io-k3-tables-openapi-generated.yml
  format: yaml
  label: Dodil DataK3 Tables API
  slug: k3-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-k3-tables-openapi-generated.yml
- filename: dodil-io-git-openapi-generated.yml
  format: yaml
  label: Dodil Git API
  slug: git-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-git-openapi-generated.yml
- filename: dodil-io-registry-openapi-generated.yml
  format: yaml
  label: Dodil Registry API
  slug: registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-registry-openapi-generated.yml
- filename: dodil-io-appid-openapi-generated.yml
  format: yaml
  label: Dodil AppID API
  slug: appid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-appid-openapi-generated.yml
- filename: dodil-io-appid-issuer-openapi-generated.yml
  format: yaml
  label: Dodil AppID Issuer API
  slug: appid-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dodil-io/openapi/_ae-authored/dodil-io-appid-issuer-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: dodil.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 14:02:42 2027 GMT
  host: dodil.io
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
name: Dodil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dodil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Dodil
provider_slug: dodil-io
slug: dodil-io-domain-security
source_filename: dodil-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dodil.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 14:02:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dodil.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dodil-io/security/dodil-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cloud Computing
- Serverless
- Database
- Vector Search
- Inference
- Workflows
- Version Control
- Container Registry
- Identity
- MCP
---
