---
api_specs:
- filename: dropcontact-account-api-openapi.yml
  format: yaml
  label: Dropcontact Account API
  slug: dropcontact-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropcontact/openapi/dropcontact-account-api-openapi.yml
- filename: dropcontact-enrich-api-openapi.yml
  format: yaml
  label: Dropcontact Enrich API
  slug: dropcontact-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropcontact/openapi/dropcontact-enrich-api-openapi.yml
- filename: dropcontact-webhook-api-openapi.yml
  format: yaml
  label: Dropcontact Webhook API
  slug: dropcontact-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropcontact/openapi/dropcontact-webhook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:devops@dropcontact.io"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dropcontact.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 00:20:34 2027 GMT
  host: dropcontact.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 25 23:59:59 2027 GMT
  host: developer.dropcontact.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 07:40:21 2027 GMT
  host: api.dropcontact.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dropcontact Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dropcontact, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dropcontact
provider_slug: dropcontact
slug: dropcontact-domain-security
source_filename: dropcontact-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dropcontact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:20:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.dropcontact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.dropcontact.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:40:21 2027 GMT\n  hsts: null\ndomains:\n- domain: dropcontact.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:devops@dropcontact.io\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n\
  \  - apple\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dropcontact/security/dropcontact-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- B2B
- Email Finder
- Data Enrichment
- GDPR
- CRM Integration
---
