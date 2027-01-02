---
api_specs:
- filename: numspot-catalogue-api-openapi.yml
  format: yaml
  label: Numspot Catalogue API
  slug: numspot-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-catalogue-api-openapi.yml
- filename: numspot-compute-api-openapi.yml
  format: yaml
  label: Numspot Compute API
  slug: numspot-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-compute-api-openapi.yml
- filename: numspot-connectivity-api-openapi.yml
  format: yaml
  label: Numspot Connectivity API
  slug: numspot-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-connectivity-api-openapi.yml
- filename: numspot-identity-access-management-api-openapi.yml
  format: yaml
  label: Numspot Identity Access Management API
  slug: numspot-identity-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-identity-access-management-api-openapi.yml
- filename: numspot-inventory-api-openapi.yml
  format: yaml
  label: Numspot Inventory API
  slug: numspot-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-inventory-api-openapi.yml
- filename: numspot-kubernetes-api-openapi.yml
  format: yaml
  label: Numspot Kubernetes API
  slug: numspot-kubernetes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-kubernetes-api-openapi.yml
- filename: numspot-object-storage-api-openapi.yml
  format: yaml
  label: Numspot Object Storage API
  slug: numspot-object-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-object-storage-api-openapi.yml
- filename: numspot-postgresql-api-openapi.yml
  format: yaml
  label: Numspot Postgre SQL API
  slug: numspot-postgresql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-postgresql-api-openapi.yml
- filename: numspot-registry-api-openapi.yml
  format: yaml
  label: Numspot Registry API
  slug: numspot-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-registry-api-openapi.yml
- filename: numspot-secret-api-openapi.yml
  format: yaml
  label: Numspot Secret API
  slug: numspot-secret-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/numspot/openapi/numspot-secret-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: numspot.com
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
- cert_expires: Mar 11 21:43:32 2027 GMT
  host: numspot.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 08:30:12 2027 GMT
  host: docs.numspot.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 05:18:26 2027 GMT
  host: api.eu-west-2.numspot.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Numspot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Numspot, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Numspot
provider_slug: numspot
slug: numspot-domain-security
source_filename: numspot-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: numspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 21:43:32 2027 GMT\n  hsts: false\n- host: docs.numspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 08:30:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.eu-west-2.numspot.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 05:18:26 2027 GMT\n  hsts: null\ndomains:\n- domain: numspot.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/numspot/security/numspot-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cloud
- Sovereign Cloud
- Infrastructure-as-a-Service
- Object Storage
- Kubernetes
- France
---
