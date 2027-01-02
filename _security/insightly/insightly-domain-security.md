---
api_specs:
- filename: insightly-contacts-api-openapi.yml
  format: yaml
  label: Insightly Contacts API
  slug: insightly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-contacts-api-openapi.yml
- filename: insightly-leads-api-openapi.yml
  format: yaml
  label: Insightly Leads API
  slug: insightly-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-leads-api-openapi.yml
- filename: insightly-opportunities-api-openapi.yml
  format: yaml
  label: Insightly Opportunities API
  slug: insightly-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-opportunities-api-openapi.yml
- filename: insightly-organisations-api-openapi.yml
  format: yaml
  label: Insightly Organisations API
  slug: insightly-organisations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-organisations-api-openapi.yml
- filename: insightly-products-api-openapi.yml
  format: yaml
  label: Insightly Products API
  slug: insightly-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-products-api-openapi.yml
- filename: insightly-projects-api-openapi.yml
  format: yaml
  label: Insightly Projects API
  slug: insightly-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-projects-api-openapi.yml
- filename: insightly-quotations-api-openapi.yml
  format: yaml
  label: Insightly Quotations API
  slug: insightly-quotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/insightly/openapi/insightly-quotations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:devops-insightly+caa-policy@unbounce.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: insightly.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 19 07:11:40 2027 GMT
  host: www.insightly.com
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
- cert_expires: Jun 25 00:19:55 2027 GMT
  host: api.insightly.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Insightly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Insightly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Insightly
provider_slug: insightly
slug: insightly-domain-security
source_filename: insightly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.insightly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:11:40 2027 GMT\n  hsts: false\n- host: api.insightly.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 25 00:19:55 2027 GMT\n  hsts: false\ndomains:\n- domain: insightly.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:devops-insightly+caa-policy@unbounce.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/insightly/security/insightly-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- CRM
- Project Management
- Lead Management
- Opportunities
- Contacts
- Small Business
---
