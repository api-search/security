---
api_specs:
- filename: mentionkit-com-keywords-api-openapi.yml
  format: yaml
  label: Mentionkit Keywords API
  slug: mentionkit-com-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionkit-com/openapi/mentionkit-com-keywords-api-openapi.yml
- filename: mentionkit-com-mentions-api-openapi.yml
  format: yaml
  label: Mentionkit Mentions API
  slug: mentionkit-com-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionkit-com/openapi/mentionkit-com-mentions-api-openapi.yml
- filename: mentionkit-com-organization-api-openapi.yml
  format: yaml
  label: Mentionkit Organization API
  slug: mentionkit-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionkit-com/openapi/mentionkit-com-organization-api-openapi.yml
- filename: mentionkit-com-projects-api-openapi.yml
  format: yaml
  label: Mentionkit Projects API
  slug: mentionkit-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentionkit-com/openapi/mentionkit-com-projects-api-openapi.yml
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
  domain: mentionkit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 18:34:37 2027 GMT
  host: mentionkit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 12:38:25 2027 GMT
  host: api.mentionkit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Mentionkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mentionkit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mentionkit
provider_slug: mentionkit-com
slug: mentionkit-com-domain-security
source_filename: mentionkit-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mentionkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 18:34:37 2027 GMT\n  hsts: false\n- host: api.mentionkit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 12:38:25 2027 GMT\n  hsts: false\ndomains:\n- domain: mentionkit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mentionkit-com/security/mentionkit-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Social Listening
- Brand Monitoring
- Webhook
- Software-as-a-Service
---
