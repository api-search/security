---
api_specs:
- filename: ukm-metadata-api-openapi.yml
  format: yaml
  label: Universiti Kebangsaan Malaysia Metadata API
  slug: ukm-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukm/openapi/ukm-metadata-api-openapi.yml
- filename: ukm-oai-pmh-api-openapi.yml
  format: yaml
  label: Universiti Kebangsaan Malaysia OAI PMH API
  slug: ukm-oai-pmh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukm/openapi/ukm-oai-pmh-api-openapi.yml
- filename: ukm-single-sign-on-api-openapi.yml
  format: yaml
  label: Universiti Kebangsaan Malaysia Single Sign-On API
  slug: ukm-single-sign-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukm/openapi/ukm-single-sign-on-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ukm.my
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issuewild "sectigo.com"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:information.security@jisc.ac.uk"
  - 0 issue "amazontrust.com"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opendoar.ac.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  4 23:59:59 2027 GMT
  host: www.ukm.my
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 26 09:49:59 2027 GMT
  host: opendoar.ac.uk
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: journalarticle.ukm.my
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Universiti Kebangsaan Malaysia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Universiti Kebangsaan Malaysia, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Universiti Kebangsaan Malaysia
provider_slug: ukm
slug: ukm-domain-security
source_filename: ukm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ukm.my\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: opendoar.ac.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 09:49:59 2027 GMT\n  hsts: true\n  hsts_max_age: 0\n- host: journalarticle.ukm.my\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: ukm.my\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opendoar.ac.uk\n  dnssec: false\n  dnssec_validated: false\n  caa:\n \
  \ - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:information.security@jisc.ac.uk\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukm/security/ukm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- University
- Higher Education
- Education
- Research
- Malaysia
- Southeast Asia
- Identity Federation
- SAML
- Research Repository
- Institutional Repository
- OAI-PMH
- Open Access
- Scholarly Publishing
- Library
- Theses
---
