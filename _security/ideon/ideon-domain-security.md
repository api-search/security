---
api_specs:
- filename: ideon-ideon-api-api-openapi.yml
  format: yaml
  label: Ideon Ideon API
  slug: ideon-ideon-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideon/openapi/ideon-ideon-api-api-openapi.yml
- filename: ideon-networks-api-openapi.yml
  format: yaml
  label: Ideon Networks API
  slug: ideon-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideon/openapi/ideon-networks-api-openapi.yml
- filename: ideon-providers-api-openapi.yml
  format: yaml
  label: Ideon Providers API
  slug: ideon-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ideon/openapi/ideon-providers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 iodef "mailto:infosec@ideonapi.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ideonapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 27 16:50:29 2027 GMT
  host: www.ideonapi.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: docs.ideonapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 06:49:22 2027 GMT
  host: api.ideonapi.com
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
name: Ideon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ideon, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Ideon
provider_slug: ideon
slug: ideon-domain-security
source_filename: ideon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ideonapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:50:29 2027 GMT\n  hsts: false\n- host: docs.ideonapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: false\n- host: api.ideonapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 06:49:22 2027 GMT\n  hsts: null\ndomains:\n- domain: ideonapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 iodef \"mailto:infosec@ideonapi.com\"\
  \n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ideon/security/ideon-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Benefits
- Data
- Health Tech
---
