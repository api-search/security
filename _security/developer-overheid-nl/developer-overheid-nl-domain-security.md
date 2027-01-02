---
api_specs:
- filename: don-schema-register-openapi.json
  format: json
  label: Schema-register API
  slug: schema-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-schema-register-openapi.json
- filename: don-tools-api-openapi.yaml
  format: yaml
  label: Tools API
  slug: tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-tools-api-openapi.yaml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:systemteam@logius.nl"
  - 0 issue "sectigo.com"
  - 0 issue "digicert.com"
  - 0 issue "quovadisglobal.com"
  - 0 issue "certsign.ro"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: overheid.nl
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: digilab.network
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Dec 23 05:56:54 2026 GMT
  host: apis.developer.overheid.nl
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 23 05:56:59 2026 GMT
  host: api.developer.overheid.nl
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.don.apps.digilab.network
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Dutch Government API Register Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dutch Government API Register, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Dutch Government API Register
provider_slug: developer-overheid-nl
slug: developer-overheid-nl-domain-security
source_filename: developer-overheid-nl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apis.developer.overheid.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 05:56:54 2026 GMT\n  hsts: false\n- host: api.developer.overheid.nl\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 23 05:56:59 2026 GMT\n  hsts: null\n- host: api.don.apps.digilab.network\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: overheid.nl\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:systemteam@logius.nl\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"quovadisglobal.com\"\n  - 0 issue \"certsign.ro\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: digilab.network\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/developer-overheid-nl/security/developer-overheid-nl-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Government
- Netherlands
- Open Data
- Transparency
---
