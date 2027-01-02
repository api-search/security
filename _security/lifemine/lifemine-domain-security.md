---
api_specs:
- filename: lifemine-board-api-openapi.yml
  format: yaml
  label: LifeMine Board API
  slug: lifemine-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-board-api-openapi.yml
- filename: lifemine-departments-api-openapi.yml
  format: yaml
  label: LifeMine Departments API
  slug: lifemine-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-departments-api-openapi.yml
- filename: lifemine-education-api-openapi.yml
  format: yaml
  label: LifeMine Education API
  slug: lifemine-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-education-api-openapi.yml
- filename: lifemine-jobs-api-openapi.yml
  format: yaml
  label: LifeMine Jobs API
  slug: lifemine-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-jobs-api-openapi.yml
- filename: lifemine-offices-api-openapi.yml
  format: yaml
  label: LifeMine Offices API
  slug: lifemine-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-offices-api-openapi.yml
- filename: lifemine-sections-api-openapi.yml
  format: yaml
  label: LifeMine Sections API
  slug: lifemine-sections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lifemine/openapi/lifemine-sections-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lifeminetx.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - openai
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 iodef "mailto:infrasec@greenhouse.io"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: greenhouse.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - stripe
  - twilio
  - zoom
hosts:
- cert_expires: Jan 23 02:48:02 2027 GMT
  host: lifeminetx.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: boards-api.greenhouse.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LifeMine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LifeMine, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LifeMine
provider_slug: lifemine
slug: lifemine-domain-security
source_filename: lifemine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lifeminetx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 02:48:02 2027 GMT\n  hsts: false\n- host: boards-api.greenhouse.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: lifeminetx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: greenhouse.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"globalsign.com\"\
  \n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 iodef \"mailto:infrasec@greenhouse.io\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  - twilio\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifemine/security/lifemine-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Biotechnology
- Pharmaceuticals
- Drug Discovery
- Life Sciences
- Clinical Trials
- Genomics
- Content
- Careers
- WordPress
---
