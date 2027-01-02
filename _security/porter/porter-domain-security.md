---
api_specs:
- filename: porter-bundles-api-openapi.yml
  format: yaml
  label: Porter Bundles API
  slug: porter-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/porter/openapi/porter-bundles-api-openapi.yml
- filename: porter-credentialsets-api-openapi.yml
  format: yaml
  label: Porter CredentialSets API
  slug: porter-credentialsets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/porter/openapi/porter-credentialsets-api-openapi.yml
- filename: porter-installations-api-openapi.yml
  format: yaml
  label: Porter Installations API
  slug: porter-installations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/porter/openapi/porter-installations-api-openapi.yml
- filename: porter-parametersets-api-openapi.yml
  format: yaml
  label: Porter ParameterSets API
  slug: porter-parametersets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/porter/openapi/porter-parametersets-api-openapi.yml
- filename: porter-runs-api-openapi.yml
  format: yaml
  label: Porter Runs API
  slug: porter-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/porter/openapi/porter-runs-api-openapi.yml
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
  domain: porter.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 13 06:14:51 2027 GMT
  host: porter.sh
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
name: Porter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Porter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Porter
provider_slug: porter
slug: porter-domain-security
source_filename: porter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: porter.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:14:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: porter.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/porter/security/porter-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud-Native
- CNAB
- DevOps
- Kubernetes
- Package Manager
---
