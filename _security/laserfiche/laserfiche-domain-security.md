---
api_specs:
- filename: laserfiche-oauth-api-openapi.yml
  format: yaml
  label: Laserfiche OAuth API
  slug: laserfiche-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserfiche/openapi/laserfiche-oauth-api-openapi.yml
- filename: laserfiche-odata4-api-openapi.yml
  format: yaml
  label: Laserfiche Odata4 API
  slug: laserfiche-odata4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserfiche/openapi/laserfiche-odata4-api-openapi.yml
- filename: laserfiche-repositories-api-openapi.yml
  format: yaml
  label: Laserfiche Repositories API
  slug: laserfiche-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserfiche/openapi/laserfiche-repositories-api-openapi.yml
- filename: laserfiche-repository-api-openapi.yml
  format: yaml
  label: Laserfiche Repository API
  slug: laserfiche-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laserfiche/openapi/laserfiche-repository-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "amazon.com"
  - 0 issuewild "godaddy.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: laserfiche.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - notion
  - openai
hosts:
- cert_expires: Feb 27 09:50:03 2027 GMT
  host: www.laserfiche.com
  hsts: true
  hsts_max_age: 31622400
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 10:15:20 2027 GMT
  host: developer.laserfiche.com
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 14:26:26 2027 GMT
  host: api.laserfiche.com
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
name: Laserfiche Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Laserfiche, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Laserfiche
provider_slug: laserfiche
slug: laserfiche-domain-security
source_filename: laserfiche-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.laserfiche.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:50:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31622400\n- host: developer.laserfiche.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 10:15:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.laserfiche.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 14:26:26 2027 GMT\n  hsts: null\ndomains:\n- domain: laserfiche.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"amazon.com\"\
  \n  - 0 issuewild \"godaddy.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - notion\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/laserfiche/security/laserfiche-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Enterprise Content Management
- Document Management
- Process Automation
- Artificial Intelligence
---
