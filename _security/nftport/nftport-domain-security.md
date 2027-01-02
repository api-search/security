---
api_specs:
- filename: nftport-collection-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Collection contracts API
  slug: nftport-collection-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-collection-contracts-api-openapi.yml
- filename: nftport-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Contracts API
  slug: nftport-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-contracts-api-openapi.yml
- filename: nftport-contracts-metadata-assets-api-openapi.yml
  format: yaml
  label: NFTPort Contracts, Metadata & Assets API
  slug: nftport-contracts-metadata-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-contracts-metadata-assets-api-openapi.yml
- filename: nftport-easy-minting-api-openapi.yml
  format: yaml
  label: NFTPort Easy minting API
  slug: nftport-easy-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-easy-minting-api-openapi.yml
- filename: nftport-mints-api-openapi.yml
  format: yaml
  label: NFTPort Mints API
  slug: nftport-mints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-mints-api-openapi.yml
- filename: nftport-ownership-api-openapi.yml
  format: yaml
  label: NFTPort Ownership API
  slug: nftport-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-ownership-api-openapi.yml
- filename: nftport-product-batch-minting-api-openapi.yml
  format: yaml
  label: NFTPort Product batch minting API
  slug: nftport-product-batch-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-batch-minting-api-openapi.yml
- filename: nftport-product-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Product contracts API
  slug: nftport-product-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-contracts-api-openapi.yml
- filename: nftport-product-minting-api-openapi.yml
  format: yaml
  label: NFTPort Product minting API
  slug: nftport-product-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-minting-api-openapi.yml
- filename: nftport-search-api-openapi.yml
  format: yaml
  label: NFTPort Search API
  slug: nftport-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-search-api-openapi.yml
- filename: nftport-storage-api-openapi.yml
  format: yaml
  label: NFTPort Storage API
  slug: nftport-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-storage-api-openapi.yml
- filename: nftport-transactions-api-openapi.yml
  format: yaml
  label: NFTPort Transactions API
  slug: nftport-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-transactions-api-openapi.yml
- filename: nftport-user-api-openapi.yml
  format: yaml
  label: NFTPort User API
  slug: nftport-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nftport.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- host: www.nftport.xyz
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: NFTPort Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NFTPort, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NFTPort
provider_slug: nftport
slug: nftport-domain-security
source_filename: nftport-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nftport.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: nftport.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nftport/security/nftport-domain-security.yml
summary_line: DMARC
tags:
- Company
---
