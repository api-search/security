---
api_specs:
- filename: persistiq-campaigns-api-openapi.yml
  format: yaml
  label: PersistIQ Campaigns API
  slug: persistiq-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-campaigns-api-openapi.yml
- filename: persistiq-do-not-contact-domains-api-openapi.yml
  format: yaml
  label: PersistIQ Do Not Contact Domains API
  slug: persistiq-do-not-contact-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-do-not-contact-domains-api-openapi.yml
- filename: persistiq-events-api-openapi.yml
  format: yaml
  label: PersistIQ Events API
  slug: persistiq-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-events-api-openapi.yml
- filename: persistiq-lead-fields-api-openapi.yml
  format: yaml
  label: PersistIQ Lead Fields API
  slug: persistiq-lead-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-lead-fields-api-openapi.yml
- filename: persistiq-lead-statuses-api-openapi.yml
  format: yaml
  label: PersistIQ Lead Statuses API
  slug: persistiq-lead-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-lead-statuses-api-openapi.yml
- filename: persistiq-leads-api-openapi.yml
  format: yaml
  label: PersistIQ Leads API
  slug: persistiq-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-leads-api-openapi.yml
- filename: persistiq-users-api-openapi.yml
  format: yaml
  label: PersistIQ Users API
  slug: persistiq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-users-api-openapi.yml
- filename: persistiq-campaign-leads-api-openapi.yml
  format: yaml
  label: PersistIQ Campaign Leads API
  slug: persistiq-campaign-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-campaign-leads-api-openapi.yml
- filename: persistiq-dnc-domains-api-openapi.yml
  format: yaml
  label: PersistIQ DNC Domains API
  slug: persistiq-dnc-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-dnc-domains-api-openapi.yml
- filename: persistiq-replies-api-openapi.yml
  format: yaml
  label: PersistIQ Replies API
  slug: persistiq-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-replies-api-openapi.yml
- filename: persistiq-tags-api-openapi.yml
  format: yaml
  label: PersistIQ Tags API
  slug: persistiq-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-tags-api-openapi.yml
- filename: persistiq-webhook-plugin-api-openapi.yml
  format: yaml
  label: PersistIQ Webhook Plugin API
  slug: persistiq-webhook-plugin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/persistiq/openapi/persistiq-webhook-plugin-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: persistiq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Feb  2 21:37:39 2027 GMT
  host: persistiq.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 21:37:39 2027 GMT
  host: apidocs.persistiq.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 21:37:39 2027 GMT
  host: api.persistiq.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PersistIQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PersistIQ, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PersistIQ
provider_slug: persistiq
slug: persistiq-domain-security
source_filename: persistiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: persistiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:37:39 2027 GMT\n  hsts: null\n- host: apidocs.persistiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:37:39 2027 GMT\n  hsts: false\n- host: api.persistiq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:37:39 2027 GMT\n  hsts: null\ndomains:\n- domain: persistiq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n\
  \  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/persistiq/security/persistiq-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Sales Engagement
- Sales
- Outbound
- Email Outreach
- CRM
- Lead Management
- Marketing
- Webhook
- SEP
---
