---
api_specs:
- filename: university-of-bern-activities-api-openapi.yml
  format: yaml
  label: University of Bern Activities API
  slug: university-of-bern-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-activities-api-openapi.yml
- filename: university-of-bern-client-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Client Prefixes API
  slug: university-of-bern-client-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-client-prefixes-api-openapi.yml
- filename: university-of-bern-clients-api-openapi.yml
  format: yaml
  label: University of Bern Clients API
  slug: university-of-bern-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-clients-api-openapi.yml
- filename: university-of-bern-credentials-api-openapi.yml
  format: yaml
  label: University of Bern Credentials API
  slug: university-of-bern-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-credentials-api-openapi.yml
- filename: university-of-bern-doi-api-openapi.yml
  format: yaml
  label: University of Bern Doi API
  slug: university-of-bern-doi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-doi-api-openapi.yml
- filename: university-of-bern-dois-api-openapi.yml
  format: yaml
  label: University of Bern Dois API
  slug: university-of-bern-dois-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-dois-api-openapi.yml
- filename: university-of-bern-events-api-openapi.yml
  format: yaml
  label: University of Bern Events API
  slug: university-of-bern-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-events-api-openapi.yml
- filename: university-of-bern-heartbeat-api-openapi.yml
  format: yaml
  label: University of Bern Heartbeat API
  slug: university-of-bern-heartbeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-heartbeat-api-openapi.yml
- filename: university-of-bern-media-api-openapi.yml
  format: yaml
  label: University of Bern Media API
  slug: university-of-bern-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-media-api-openapi.yml
- filename: university-of-bern-metadata-api-openapi.yml
  format: yaml
  label: University of Bern Metadata API
  slug: university-of-bern-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-metadata-api-openapi.yml
- filename: university-of-bern-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Prefixes API
  slug: university-of-bern-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-prefixes-api-openapi.yml
- filename: university-of-bern-provider-prefixes-api-openapi.yml
  format: yaml
  label: University of Bern Provider Prefixes API
  slug: university-of-bern-provider-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-provider-prefixes-api-openapi.yml
- filename: university-of-bern-providers-api-openapi.yml
  format: yaml
  label: University of Bern Providers API
  slug: university-of-bern-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-providers-api-openapi.yml
- filename: university-of-bern-reports-api-openapi.yml
  format: yaml
  label: University of Bern Reports API
  slug: university-of-bern-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-reports-api-openapi.yml
- filename: university-of-bern-repositories-api-openapi.yml
  format: yaml
  label: University of Bern Repositories API
  slug: university-of-bern-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-repositories-api-openapi.yml
- filename: university-of-bern-usage-tracker-api-openapi.yml
  format: yaml
  label: University of Bern Usage Tracker API
  slug: university-of-bern-usage-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/university-of-bern/openapi/university-of-bern-usage-tracker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "awstrust.com"
  - 0 issue "emsign.com"
  - 0 iodef "mailto:pki@unibe.ch"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unibe.ch
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - microsoft
hosts:
- cert_expires: Feb 12 07:35:08 2027 GMT
  host: www.unibe.ch
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 07:08:42 2027 GMT
  host: www.ub.unibe.ch
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 00:09:11 2027 GMT
  host: boris-portal.unibe.ch
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: University of Bern Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for University of Bern, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: University of Bern
provider_slug: university-of-bern
slug: university-of-bern-domain-security
source_filename: university-of-bern-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.unibe.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:35:08 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: www.ub.unibe.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:08:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: boris-portal.unibe.ch\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:09:11 2027 GMT\n  hsts: false\ndomains:\n- domain: unibe.ch\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"emsign.com\"\n  - 0 iodef \"mailto:pki@unibe.ch\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n\
  \  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/university-of-bern/security/university-of-bern-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- University
- Higher Education
- Education
- Switzerland
- Public Research University
- Research
- Open Science
- Open Access
- Institutional Repository
- Library
- OAI-PMH
- Identity Federation
- Shibboleth
- Research Computing
- Scholarly Publishing
---
