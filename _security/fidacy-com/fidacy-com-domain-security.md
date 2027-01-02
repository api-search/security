---
api_specs:
- filename: fidacy-com-agents-api-openapi.yml
  format: yaml
  label: Fidacy Agents API
  slug: fidacy-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-agents-api-openapi.yml
- filename: fidacy-com-api-keys-api-openapi.yml
  format: yaml
  label: Fidacy API Keys API
  slug: fidacy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-api-keys-api-openapi.yml
- filename: fidacy-com-assess-api-openapi.yml
  format: yaml
  label: Fidacy Assess API
  slug: fidacy-com-assess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-assess-api-openapi.yml
- filename: fidacy-com-audit-api-openapi.yml
  format: yaml
  label: Fidacy Audit API
  slug: fidacy-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-audit-api-openapi.yml
- filename: fidacy-com-mandates-api-openapi.yml
  format: yaml
  label: Fidacy Mandates API
  slug: fidacy-com-mandates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-mandates-api-openapi.yml
- filename: fidacy-com-policies-api-openapi.yml
  format: yaml
  label: Fidacy Policies API
  slug: fidacy-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-policies-api-openapi.yml
- filename: fidacy-com-public-api-openapi.yml
  format: yaml
  label: Fidacy Public API
  slug: fidacy-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-public-api-openapi.yml
- filename: fidacy-com-webhooks-api-openapi.yml
  format: yaml
  label: Fidacy Webhooks API
  slug: fidacy-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fidacy-com/openapi/fidacy-com-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fidacy.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 23 14:08:33 2027 GMT
  host: fidacy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fidacy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fidacy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Fidacy
provider_slug: fidacy-com
slug: fidacy-com-domain-security
source_filename: fidacy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fidacy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 14:08:33 2027 GMT\n  hsts: false\ndomains:\n- domain: fidacy.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fidacy-com/security/fidacy-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI
- Security
- Platform
- Enterprise
- Authority
---
