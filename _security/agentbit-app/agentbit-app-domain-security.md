---
api_specs:
- filename: agentbit-app-google-ads-account-api-openapi.yml
  format: yaml
  label: agentbit-app Google Ads - Account API
  slug: agentbit-app-google-ads-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-google-ads-account-api-openapi.yml
- filename: agentbit-app-google-ads-audit-api-openapi.yml
  format: yaml
  label: agentbit-app Google Ads - Audit API
  slug: agentbit-app-google-ads-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-google-ads-audit-api-openapi.yml
- filename: agentbit-app-google-ads-query-api-openapi.yml
  format: yaml
  label: agentbit-app Google Ads - Query API
  slug: agentbit-app-google-ads-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-google-ads-query-api-openapi.yml
- filename: agentbit-app-google-ads-read-api-openapi.yml
  format: yaml
  label: agentbit-app Google Ads - Read API
  slug: agentbit-app-google-ads-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-google-ads-read-api-openapi.yml
- filename: agentbit-app-google-ads-write-api-openapi.yml
  format: yaml
  label: agentbit-app Google Ads - Write API
  slug: agentbit-app-google-ads-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-google-ads-write-api-openapi.yml
- filename: agentbit-app-meta-ads-audit-api-openapi.yml
  format: yaml
  label: agentbit-app Meta Ads - Audit API
  slug: agentbit-app-meta-ads-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-meta-ads-audit-api-openapi.yml
- filename: agentbit-app-meta-ads-read-api-openapi.yml
  format: yaml
  label: agentbit-app Meta Ads - Read API
  slug: agentbit-app-meta-ads-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-meta-ads-read-api-openapi.yml
- filename: agentbit-app-meta-ads-write-api-openapi.yml
  format: yaml
  label: agentbit-app Meta Ads - Write API
  slug: agentbit-app-meta-ads-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentbit-app/openapi/agentbit-app-meta-ads-write-api-openapi.yml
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
  domain: agentbit.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: adwhiz.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 19:28:02 2027 GMT
  host: agentbit.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 07:31:15 2027 GMT
  host: mcp.adwhiz.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: agentbit-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agentbit-app, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: agentbit-app
provider_slug: agentbit-app
slug: agentbit-app-domain-security
source_filename: agentbit-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentbit.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:28:02 2027 GMT\n  hsts: false\n- host: mcp.adwhiz.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:31:15 2027 GMT\n  hsts: null\ndomains:\n- domain: agentbit.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: adwhiz.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentbit-app/security/agentbit-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Tools
- Pay-per-call
- Data
---
