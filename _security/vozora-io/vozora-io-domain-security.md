---
api_specs:
- filename: vozora-io-account-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Account API
  slug: vozora-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-account-api-openapi.yml
- filename: vozora-io-backups-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Backups API
  slug: vozora-io-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-backups-api-openapi.yml
- filename: vozora-io-billing-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Billing API
  slug: vozora-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-billing-api-openapi.yml
- filename: vozora-io-buckets-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Buckets API
  slug: vozora-io-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-buckets-api-openapi.yml
- filename: vozora-io-dns-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Dns API
  slug: vozora-io-dns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-dns-api-openapi.yml
- filename: vozora-io-firewall-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewall API
  slug: vozora-io-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewall-api-openapi.yml
- filename: vozora-io-firewalls-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Firewalls API
  slug: vozora-io-firewalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-firewalls-api-openapi.yml
- filename: vozora-io-images-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Images API
  slug: vozora-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-images-api-openapi.yml
- filename: vozora-io-networks-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Networks API
  slug: vozora-io-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-networks-api-openapi.yml
- filename: vozora-io-plans-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Plans API
  slug: vozora-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-plans-api-openapi.yml
- filename: vozora-io-servers-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Servers API
  slug: vozora-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-servers-api-openapi.yml
- filename: vozora-io-snapshots-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Snapshots API
  slug: vozora-io-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-snapshots-api-openapi.yml
- filename: vozora-io-ssh-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Ssh API
  slug: vozora-io-ssh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-ssh-api-openapi.yml
- filename: vozora-io-storage-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Storage API
  slug: vozora-io-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-storage-api-openapi.yml
- filename: vozora-io-volumes-api-openapi.yml
  format: yaml
  label: Bankside Technology Ltd Volumes API
  slug: vozora-io-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vozora-io/openapi/vozora-io-volumes-api-openapi.yml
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
  domain: vozora.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 20:51:05 2027 GMT
  host: vozora.io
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
- cert_expires: Feb 12 20:51:05 2027 GMT
  host: www.vozora.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Bankside Technology Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bankside Technology Ltd, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Bankside Technology Ltd
provider_slug: vozora-io
slug: vozora-io-domain-security
source_filename: vozora-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vozora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.vozora.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: vozora.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vozora-io/security/vozora-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Hosting
- VPS
- United Kingdom
- Cloud
- Infrastructure
---
