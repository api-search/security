---
api_specs:
- filename: charles-languages-api-openapi.yml
  format: yaml
  label: LINDAT Translation Languages API
  slug: charles-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-languages-api-openapi.yml
- filename: charles-models-api-openapi.yml
  format: yaml
  label: LINDAT Translation Models API
  slug: charles-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-models-api-openapi.yml
- filename: charles-root-api-openapi.yml
  format: yaml
  label: LINDAT Translation Root API
  slug: charles-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-root-api-openapi.yml
- filename: charles-udpipe-api-openapi.yml
  format: yaml
  label: LINDAT UDPipe API
  slug: lindat-udpipe
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-udpipe-api-openapi.yml
- filename: charles-nametag-api-openapi.yml
  format: yaml
  label: LINDAT NameTag API
  slug: lindat-nametag
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-nametag-api-openapi.yml
- filename: charles-morphodita-api-openapi.yml
  format: yaml
  label: LINDAT MorphoDiTa API
  slug: lindat-morphodita
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-morphodita-api-openapi.yml
- filename: charles-korektor-api-openapi.yml
  format: yaml
  label: LINDAT Korektor API
  slug: lindat-korektor
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charles/openapi/charles-korektor-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "harica.gr"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:tcs@cuni.cz"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cuni.cz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 28 08:27:39 2027 GMT
  host: www.cuni.cz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 08:41:50 2027 GMT
  host: lindat.mff.cuni.cz
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 09:13:48 2027 GMT
  host: dspace.cuni.cz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Charles University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Charles University, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Charles University
provider_slug: charles
slug: charles-domain-security
source_filename: charles-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cuni.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 08:27:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lindat.mff.cuni.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:41:50 2027 GMT\n  hsts: false\n- host: dspace.cuni.cz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 09:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: cuni.cz\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"harica.gr\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:tcs@cuni.cz\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charles/security/charles-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Czechia
- Europe
- Language Technology
- Natural Language Processing
- Machine Translation
- Research Repository
- Identity Federation
- OAI-PMH
- CLARIN
---
