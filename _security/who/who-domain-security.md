---
api_specs:
- filename: who-foundation-api-openapi.yml
  format: yaml
  label: World Health Organization (WHO) Foundation API
  slug: who-foundation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/who/openapi/who-foundation-api-openapi.yml
- filename: who-icd10-api-openapi.yml
  format: yaml
  label: World Health Organization (WHO) ICD10 API
  slug: who-icd10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/who/openapi/who-icd10-api-openapi.yml
- filename: who-linearization-classification-endpoints-api-openapi.yml
  format: yaml
  label: World Health Organization (WHO) Linearization (classification endpoints) API
  slug: who-linearization-classification-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/who/openapi/who-linearization-classification-endpoints-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: who.int
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - microsoft
- bimi: false
  caa:
  - 0 issue "digicert.com; account=37519e363bd0f3f470682383a25b2daa13232906ff77b9eb03d1269486782a2a"
  - 0 issue "digicert.com; account=4735470c395ee719a2a0c2a15a49193ff5add1d47d164d31d186797e73892a18"
  - 0 contactemail "caarecordaware@microsoft.com"
  - 0 issue "microsoft.com"
  - 0 issuewild "microsoft.com"
  - 0 issue "digicert.com; account=488f180f66637f6181c0f055bdfe0e1c40852d9cc7ac5affded3c97e2fab3f1e"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: azureedge.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 24 20:41:52 2027 GMT
  host: www.who.int
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 24 18:34:13 2027 GMT
  host: ghoapi.azureedge.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: World Health Organization (WHO) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for World Health Organization (WHO), probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: World Health Organization (WHO)
provider_slug: who
slug: who-domain-security
source_filename: who-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.who.int\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 20:41:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ghoapi.azureedge.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 18:34:13 2027 GMT\n  hsts: null\ndomains:\n- domain: who.int\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: azureedge.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=37519e363bd0f3f470682383a25b2daa13232906ff77b9eb03d1269486782a2a\"\n  - 0 issue \"digicert.com; account=4735470c395ee719a2a0c2a15a49193ff5add1d47d164d31d186797e73892a18\"\n  - 0 contactemail \"caarecordaware@microsoft.com\"\n  - 0 issue \"microsoft.com\"\n  - 0 issuewild \"microsoft.com\"\n  - 0 issue \"digicert.com; account=488f180f66637f6181c0f055bdfe0e1c40852d9cc7ac5affded3c97e2fab3f1e\"\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/who/security/who-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Global Health
- Disease Surveillance
- Immunization
- Health Statistics
- ICD
- WHO
- United Nations
- Open Data
---
