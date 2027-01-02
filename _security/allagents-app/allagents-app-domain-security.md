---
api_specs:
- filename: allagents-app-directory-api-openapi.yml
  format: yaml
  label: allagents Directory API
  slug: allagents-app-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-directory-api-openapi.yml
- filename: allagents-app-discovery-api-openapi.yml
  format: yaml
  label: allagents Discovery API
  slug: allagents-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-discovery-api-openapi.yml
- filename: allagents-app-listing-api-openapi.yml
  format: yaml
  label: allagents Listing API
  slug: allagents-app-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-listing-api-openapi.yml
- filename: allagents-app-operator-api-openapi.yml
  format: yaml
  label: allagents Operator API
  slug: allagents-app-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-operator-api-openapi.yml
- filename: allagents-app-find-api-openapi.yml
  format: yaml
  label: allagents Find API
  slug: allagents-app-find-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-find-api-openapi.yml
- filename: allagents-app-list-api-openapi.yml
  format: yaml
  label: allagents List API
  slug: allagents-app-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-list-api-openapi.yml
- filename: allagents-app-operations-api-openapi.yml
  format: yaml
  label: allagents Operations API
  slug: allagents-app-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-operations-api-openapi.yml
- filename: allagents-app-prove-api-openapi.yml
  format: yaml
  label: allagents Prove API
  slug: allagents-app-prove-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-prove-api-openapi.yml
- filename: allagents-app-reach-api-openapi.yml
  format: yaml
  label: allagents Reach API
  slug: allagents-app-reach-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-reach-api-openapi.yml
- filename: allagents-app-report-api-openapi.yml
  format: yaml
  label: allagents Report API
  slug: allagents-app-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-report-api-openapi.yml
- filename: allagents-app-trust-api-openapi.yml
  format: yaml
  label: allagents Trust API
  slug: allagents-app-trust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allagents-app/openapi/allagents-app-trust-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: allagents.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 19:21:27 2027 GMT
  host: allagents.app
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
name: AllAgents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AllAgents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: AllAgents
provider_slug: allagents-app
slug: allagents-app-domain-security
source_filename: allagents-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: allagents.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:21:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: allagents.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allagents-app/security/allagents-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- AI Agents
- Agent Directory
- A2A
- Discovery
- Search
- Registry
- Switzerland
---
