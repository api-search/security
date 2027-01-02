---
api_specs:
- filename: exclaimer-end-users-api-openapi.yml
  format: yaml
  label: Exclaimer End Users API
  slug: exclaimer-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-end-users-api-openapi.yml
- filename: exclaimer-mailboxes-api-openapi.yml
  format: yaml
  label: Exclaimer Mailboxes API
  slug: exclaimer-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-mailboxes-api-openapi.yml
- filename: exclaimer-miscellaneous-api-openapi.yml
  format: yaml
  label: Exclaimer Miscellaneous API
  slug: exclaimer-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-miscellaneous-api-openapi.yml
- filename: exclaimer-msp-api-openapi.yml
  format: yaml
  label: Exclaimer MSP API
  slug: exclaimer-msp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-msp-api-openapi.yml
- filename: exclaimer-reference-resources-api-openapi.yml
  format: yaml
  label: Exclaimer Reference Resources API
  slug: exclaimer-reference-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-reference-resources-api-openapi.yml
- filename: exclaimer-resellers-api-openapi.yml
  format: yaml
  label: Exclaimer Resellers API
  slug: exclaimer-resellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-resellers-api-openapi.yml
- filename: exclaimer-subscription-transfers-api-openapi.yml
  format: yaml
  label: Exclaimer Subscription Transfers API
  slug: exclaimer-subscription-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-subscription-transfers-api-openapi.yml
- filename: exclaimer-subscription-users-api-openapi.yml
  format: yaml
  label: Exclaimer Subscription Users API
  slug: exclaimer-subscription-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-subscription-users-api-openapi.yml
- filename: exclaimer-subscriptions-api-openapi.yml
  format: yaml
  label: Exclaimer Subscriptions API
  slug: exclaimer-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exclaimer/openapi/exclaimer-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:dnsadmin@exclaimer.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: exclaimer.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - hubspot
  - zoom
hosts:
- cert_expires: Mar  8 19:21:11 2027 GMT
  host: exclaimer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 20:06:23 2027 GMT
  host: cloudapi.exclaimer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Exclaimer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exclaimer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Exclaimer
provider_slug: exclaimer
slug: exclaimer-domain-security
source_filename: exclaimer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exclaimer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 19:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: cloudapi.exclaimer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:06:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exclaimer.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:dnsadmin@exclaimer.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exclaimer/security/exclaimer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Email
- Email Signatures
- Email Signature Management
- Microsoft 365
- Google Workspace
- Marketing
- Productivity
- Software-as-a-Service
- Security
---
