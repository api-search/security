---
api_specs:
- filename: plunk-campaigns-api-openapi.yml
  format: yaml
  label: Plunk Campaigns API
  slug: plunk-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-campaigns-api-openapi.yml
- filename: plunk-contacts-api-openapi.yml
  format: yaml
  label: Plunk Contacts API
  slug: plunk-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-contacts-api-openapi.yml
- filename: plunk-events-api-openapi.yml
  format: yaml
  label: Plunk Events API
  slug: plunk-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-events-api-openapi.yml
- filename: plunk-transactional-api-openapi.yml
  format: yaml
  label: Plunk Transactional API
  slug: plunk-transactional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-transactional-api-openapi.yml
- filename: plunk-public-api-api-openapi.yml
  format: yaml
  label: Plunk Public API
  slug: plunk-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-public-api-api-openapi.yml
- filename: plunk-segments-api-openapi.yml
  format: yaml
  label: Plunk Segments API
  slug: plunk-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-segments-api-openapi.yml
- filename: plunk-templates-api-openapi.yml
  format: yaml
  label: Plunk Templates API
  slug: plunk-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plunk/openapi/plunk-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: useplunk.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 05:31:31 2027 GMT
  host: www.useplunk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 05:31:38 2027 GMT
  host: docs.useplunk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 05:30:46 2027 GMT
  host: next-api.useplunk.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Plunk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plunk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Plunk
provider_slug: plunk
slug: plunk-domain-security
source_filename: plunk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useplunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:31:31 2027 GMT\n  hsts: false\n- host: docs.useplunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:31:38 2027 GMT\n  hsts: false\n- host: next-api.useplunk.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 05:30:46 2027 GMT\n  hsts: false\ndomains:\n- domain: useplunk.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plunk/security/plunk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email
- Transactional Email
- Marketing
- Automation
- Open Source
- Software-as-a-Service
- Email API
- Webhook
- Segmentation
- Workflow Automation
- Self-Hosted
- Developer Tools
---
