---
api_specs:
- filename: mailshake-com-activity-api-openapi.yml
  format: yaml
  label: Mailshake Activity API
  slug: mailshake-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-activity-api-openapi.yml
- filename: mailshake-com-auth-api-openapi.yml
  format: yaml
  label: Mailshake Auth API
  slug: mailshake-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-auth-api-openapi.yml
- filename: mailshake-com-campaigns-api-openapi.yml
  format: yaml
  label: Mailshake Campaigns API
  slug: mailshake-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-campaigns-api-openapi.yml
- filename: mailshake-com-leads-api-openapi.yml
  format: yaml
  label: Mailshake Leads API
  slug: mailshake-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-leads-api-openapi.yml
- filename: mailshake-com-push-api-openapi.yml
  format: yaml
  label: Mailshake Push API
  slug: mailshake-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-push-api-openapi.yml
- filename: mailshake-com-recipients-api-openapi.yml
  format: yaml
  label: Mailshake Recipients API
  slug: mailshake-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-recipients-api-openapi.yml
- filename: mailshake-com-replies-api-openapi.yml
  format: yaml
  label: Mailshake Replies API
  slug: mailshake-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-replies-api-openapi.yml
- filename: mailshake-com-senders-api-openapi.yml
  format: yaml
  label: Mailshake Senders API
  slug: mailshake-com-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-senders-api-openapi.yml
- filename: mailshake-com-tasks-api-openapi.yml
  format: yaml
  label: Mailshake Tasks API
  slug: mailshake-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-tasks-api-openapi.yml
- filename: mailshake-com-team-api-openapi.yml
  format: yaml
  label: Mailshake Team API
  slug: mailshake-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-team-api-openapi.yml
- filename: mailshake-com-unsubscribes-api-openapi.yml
  format: yaml
  label: Mailshake Unsubscribes API
  slug: mailshake-com-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-unsubscribes-api-openapi.yml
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
  domain: mailshake.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: mailshake.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 00:16:17 2027 GMT
  host: api-docs.mailshake.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: api.mailshake.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mailshake Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mailshake, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mailshake
provider_slug: mailshake-com
slug: mailshake-com-domain-security
source_filename: mailshake-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mailshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: false\n- host: api-docs.mailshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 00:16:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.mailshake.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mailshake.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mailshake-com/security/mailshake-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales
- Outreach
- Automation
- Email
---
