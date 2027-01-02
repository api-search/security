---
api_specs:
- filename: blog2social-com-account-api-openapi.yml
  format: yaml
  label: Blog2Social Account API
  slug: blog2social-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-account-api-openapi.yml
- filename: blog2social-com-authentication-api-openapi.yml
  format: yaml
  label: Blog2Social Authentication API
  slug: blog2social-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-authentication-api-openapi.yml
- filename: blog2social-com-insights-api-openapi.yml
  format: yaml
  label: Blog2Social Insights API
  slug: blog2social-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-insights-api-openapi.yml
- filename: blog2social-com-network-api-openapi.yml
  format: yaml
  label: Blog2Social Network API
  slug: blog2social-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-network-api-openapi.yml
- filename: blog2social-com-share-api-openapi.yml
  format: yaml
  label: Blog2Social Share API
  slug: blog2social-com-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-share-api-openapi.yml
- filename: blog2social-com-user-api-openapi.yml
  format: yaml
  label: Blog2Social User API
  slug: blog2social-com-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-user-api-openapi.yml
- filename: blog2social-com-video-api-openapi.yml
  format: yaml
  label: Blog2Social Video API
  slug: blog2social-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blog2social-com/openapi/blog2social-com-video-api-openapi.yml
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
  domain: blog2social.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: blog2social.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: docs.blog2social.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: api.blog2social.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Blog2Social Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blog2Social, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Blog2Social
provider_slug: blog2social-com
slug: blog2social-com-domain-security
source_filename: blog2social-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blog2social.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: false\n- host: docs.blog2social.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: false\n- host: api.blog2social.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: blog2social.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blog2social-com/security/blog2social-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- Automation
- WordPress
- Marketing
- Software-as-a-Service
---
