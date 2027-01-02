---
api_specs:
- filename: pangaea-doi-filter-api-openapi.yml
  format: yaml
  label: PANGAEA DOI Filter API
  slug: pangaea-doi-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangaea/openapi/pangaea-doi-filter-api-openapi.yml
- filename: pangaea-geo-filter-api-openapi.yml
  format: yaml
  label: PANGAEA Geo Filter API
  slug: pangaea-geo-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangaea/openapi/pangaea-geo-filter-api-openapi.yml
- filename: pangaea-oai-pmh-api-openapi.yml
  format: yaml
  label: PANGAEA OAI-PMH API
  slug: pangaea-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangaea/openapi/pangaea-oai-pmh-api-openapi.yml
- filename: pangaea-search-api-openapi.yml
  format: yaml
  label: PANGAEA Search API
  slug: pangaea-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangaea/openapi/pangaea-search-api-openapi.yml
- filename: pangaea-terms-api-openapi.yml
  format: yaml
  label: PANGAEA Terms API
  slug: pangaea-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangaea/openapi/pangaea-terms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "pki.dfn.de"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pangaea.de
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - cisco
  - google
hosts:
- cert_expires: Mar  3 19:09:27 2027 GMT
  host: pangaea.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 19:09:27 2027 GMT
  host: ws.pangaea.de
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 19:09:27 2027 GMT
  host: www.pangaea.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PANGAEA Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PANGAEA, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: PANGAEA
provider_slug: pangaea
slug: pangaea-domain-security
source_filename: pangaea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pangaea.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ws.pangaea.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:09:27 2027 GMT\n  hsts: false\n- host: www.pangaea.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 19:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pangaea.de\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"pki.dfn.de\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - cisco\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pangaea/security/pangaea-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Earth Science
- Ocean Data
- Climate Records
- Environmental Science
- Geoscience
- Open Data
- Scientific Data
- Research Data
- OAI-PMH
- Research Repository
---
