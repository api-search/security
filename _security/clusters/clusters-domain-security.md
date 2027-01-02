---
api_specs:
- filename: clusters-authentication-api-openapi.yml
  format: yaml
  label: Clusters Authentication API
  slug: clusters-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-authentication-api-openapi.yml
- filename: clusters-clusters-api-openapi.yml
  format: yaml
  label: Clusters API
  slug: clusters-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-clusters-api-openapi.yml
- filename: clusters-communities-api-openapi.yml
  format: yaml
  label: Clusters Communities API
  slug: clusters-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-communities-api-openapi.yml
- filename: clusters-events-api-openapi.yml
  format: yaml
  label: Clusters Events API
  slug: clusters-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-events-api-openapi.yml
- filename: clusters-names-api-openapi.yml
  format: yaml
  label: Clusters Names API
  slug: clusters-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-names-api-openapi.yml
- filename: clusters-registration-api-openapi.yml
  format: yaml
  label: Clusters Registration API
  slug: clusters-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clusters/openapi/clusters-registration-api-openapi.yml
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
  domain: clusters.xyz
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 04:59:08 2027 GMT
  host: clusters.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 11:28:15 2027 GMT
  host: docs.clusters.xyz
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
- cert_expires: Mar  6 23:20:12 2027 GMT
  host: api.clusters.xyz
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Clusters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clusters, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Clusters
provider_slug: clusters
slug: clusters-domain-security
source_filename: clusters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clusters.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:59:08 2027 GMT\n  hsts: false\n- host: docs.clusters.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:28:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.clusters.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:20:12 2027 GMT\n  hsts: false\ndomains:\n- domain: clusters.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clusters/security/clusters-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Infrastructure
- Identity
- Naming
- Blockchain
- Web3
- Wallets
- Multi-Chain
- Resolver
---
