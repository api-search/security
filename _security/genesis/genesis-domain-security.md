---
api_specs:
- filename: genesis-catalogue-api-openapi.yml
  format: yaml
  label: GENESIS Catalogue API
  slug: genesis-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-catalogue-api-openapi.yml
- filename: genesis-data-api-openapi.yml
  format: yaml
  label: GENESIS Data API
  slug: genesis-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-data-api-openapi.yml
- filename: genesis-find-api-openapi.yml
  format: yaml
  label: GENESIS Find API
  slug: genesis-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-find-api-openapi.yml
- filename: genesis-helloworld-api-openapi.yml
  format: yaml
  label: GENESIS Helloworld API
  slug: genesis-helloworld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-helloworld-api-openapi.yml
- filename: genesis-metadata-api-openapi.yml
  format: yaml
  label: GENESIS Metadata API
  slug: genesis-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-metadata-api-openapi.yml
- filename: genesis-profile-api-openapi.yml
  format: yaml
  label: GENESIS Profile API
  slug: genesis-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesis/openapi/genesis-profile-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: destatis.de
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  7 10:40:08 2027 GMT
  host: www.destatis.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 11:01:18 2027 GMT
  host: genesis.destatis.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: GENESIS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GENESIS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: GENESIS
provider_slug: genesis
slug: genesis-domain-security
source_filename: genesis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.destatis.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:40:08 2027 GMT\n  hsts: false\n- host: genesis.destatis.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 11:01:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: destatis.de\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/genesis/security/genesis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Open Data
- Public APIs
---
