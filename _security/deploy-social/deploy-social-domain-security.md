---
api_specs:
- filename: deploy-social-account-api-openapi.yml
  format: yaml
  label: deploy.social Account API
  slug: deploy-social-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deploy-social/openapi/deploy-social-account-api-openapi.yml
- filename: deploy-social-destinations-api-openapi.yml
  format: yaml
  label: deploy.social Destinations API
  slug: deploy-social-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deploy-social/openapi/deploy-social-destinations-api-openapi.yml
- filename: deploy-social-media-api-openapi.yml
  format: yaml
  label: deploy.social Media API
  slug: deploy-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deploy-social/openapi/deploy-social-media-api-openapi.yml
- filename: deploy-social-posts-api-openapi.yml
  format: yaml
  label: deploy.social Posts API
  slug: deploy-social-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deploy-social/openapi/deploy-social-posts-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: deploy.social
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 16:32:02 2027 GMT
  host: deploy.social
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:51:14 2027 GMT
  host: api.deploy.social
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: deploy.social Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for deploy.social, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: deploy.social
provider_slug: deploy-social
slug: deploy-social-domain-security
source_filename: deploy-social-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deploy.social\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 16:32:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.deploy.social\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:51:14 2027 GMT\n  hsts: null\ndomains:\n- domain: deploy.social\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deploy-social/security/deploy-social-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Social Media
- Video
- Short-Form Video
- Cross-Posting
- Scheduling
- Content Publishing
- MCP
---
