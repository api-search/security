---
api_specs:
- filename: open-container-initiative-blobs-api-openapi.yml
  format: yaml
  label: Open Container Initiative Blobs API
  slug: open-container-initiative-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-container-initiative/openapi/open-container-initiative-blobs-api-openapi.yml
- filename: open-container-initiative-manifests-api-openapi.yml
  format: yaml
  label: Open Container Initiative Manifests API
  slug: open-container-initiative-manifests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-container-initiative/openapi/open-container-initiative-manifests-api-openapi.yml
- filename: open-container-initiative-oci-distribution-specification-api-openapi.yml
  format: yaml
  label: Open Container Initiative OCI Distribution Specification API
  slug: open-container-initiative-oci-distribution-specification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-container-initiative/openapi/open-container-initiative-oci-distribution-specification-api-openapi.yml
- filename: open-container-initiative-referrers-api-openapi.yml
  format: yaml
  label: Open Container Initiative Referrers API
  slug: open-container-initiative-referrers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-container-initiative/openapi/open-container-initiative-referrers-api-openapi.yml
- filename: open-container-initiative-tags-api-openapi.yml
  format: yaml
  label: Open Container Initiative Tags API
  slug: open-container-initiative-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-container-initiative/openapi/open-container-initiative-tags-api-openapi.yml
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
  domain: opencontainers.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 04:33:41 2027 GMT
  host: opencontainers.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Open Container Initiative Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Container Initiative, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Open Container Initiative
provider_slug: open-container-initiative
slug: open-container-initiative-domain-security
source_filename: open-container-initiative-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opencontainers.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 04:33:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: opencontainers.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-container-initiative/security/open-container-initiative-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- Containers
- OCI
- Open Source
- Standards
---
