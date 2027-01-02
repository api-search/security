---
api_specs:
- filename: dryad-datasets-api-openapi.yml
  format: yaml
  label: Dryad Datasets API
  slug: dryad-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-datasets-api-openapi.yml
- filename: dryad-files-api-openapi.yml
  format: yaml
  label: Dryad Files API
  slug: dryad-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-files-api-openapi.yml
- filename: dryad-internal-api-openapi.yml
  format: yaml
  label: Dryad Internal API
  slug: dryad-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-internal-api-openapi.yml
- filename: dryad-reports-api-openapi.yml
  format: yaml
  label: Dryad Reports API
  slug: dryad-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-reports-api-openapi.yml
- filename: dryad-root-api-openapi.yml
  format: yaml
  label: Dryad Root API
  slug: dryad-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-root-api-openapi.yml
- filename: dryad-search-api-openapi.yml
  format: yaml
  label: Dryad Search API
  slug: dryad-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-search-api-openapi.yml
- filename: dryad-versions-api-openapi.yml
  format: yaml
  label: Dryad Versions API
  slug: dryad-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dryad/openapi/dryad-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: datadryad.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.datadryad.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 01:21:10 2027 GMT
  host: datadryad.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 29 23:59:59 2027 GMT
  host: sandbox.datadryad.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dryad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dryad, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Dryad
provider_slug: dryad
slug: dryad-domain-security
source_filename: dryad-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.datadryad.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: datadryad.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 01:21:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: sandbox.datadryad.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: datadryad.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dryad/security/dryad-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Research Data
- Open Science
- Research Repository
- Datasets
- Biology
- Ecology
- Open Access
---
