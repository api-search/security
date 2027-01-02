---
api_specs:
- filename: pekt-no-check-domain-api-openapi.yml
  format: yaml
  label: Datamynt AS Check Domain API
  slug: pekt-no-check-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-check-domain-api-openapi.yml
- filename: pekt-no-check-pointing-api-openapi.yml
  format: yaml
  label: Datamynt AS Check Pointing API
  slug: pekt-no-check-pointing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-check-pointing-api-openapi.yml
- filename: pekt-no-dns-records-api-openapi.yml
  format: yaml
  label: Datamynt AS Dns Records API
  slug: pekt-no-dns-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-dns-records-api-openapi.yml
- filename: pekt-no-identity-api-openapi.yml
  format: yaml
  label: Datamynt AS Identity API
  slug: pekt-no-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-identity-api-openapi.yml
- filename: pekt-no-list-extensions-api-openapi.yml
  format: yaml
  label: Datamynt AS List Extensions API
  slug: pekt-no-list-extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-list-extensions-api-openapi.yml
- filename: pekt-no-list-services-api-openapi.yml
  format: yaml
  label: Datamynt AS List Services API
  slug: pekt-no-list-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-list-services-api-openapi.yml
- filename: pekt-no-requirements-api-openapi.yml
  format: yaml
  label: Datamynt AS Requirements API
  slug: pekt-no-requirements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-requirements-api-openapi.yml
- filename: pekt-no-resolve-identity-api-openapi.yml
  format: yaml
  label: Datamynt AS Resolve Identity API
  slug: pekt-no-resolve-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-resolve-identity-api-openapi.yml
- filename: pekt-no-suggest-domains-api-openapi.yml
  format: yaml
  label: Datamynt AS Suggest Domains API
  slug: pekt-no-suggest-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pekt-no/openapi/pekt-no-suggest-domains-api-openapi.yml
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
  domain: pekt.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 17:31:19 2027 GMT
  host: pekt.no
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Datamynt AS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Datamynt AS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Datamynt AS
provider_slug: pekt-no
slug: pekt-no-domain-security
source_filename: pekt-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pekt.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 17:31:19 2027 GMT\n  hsts: false\ndomains:\n- domain: pekt.no\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pekt-no/security/pekt-no-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Domain Registration
- DNS Management
- Norwegian Business
- Software-as-a-Service
- Technology
---
