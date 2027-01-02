---
api_specs:
- filename: wikisource-citation-api-openapi.yml
  format: yaml
  label: Wikisource Citation API
  slug: wikisource-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-citation-api-openapi.yml
- filename: wikisource-math-api-openapi.yml
  format: yaml
  label: Wikisource Math API
  slug: wikisource-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-math-api-openapi.yml
- filename: wikisource-mobile-api-openapi.yml
  format: yaml
  label: Wikisource Mobile API
  slug: wikisource-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-mobile-api-openapi.yml
- filename: wikisource-page-content-api-openapi.yml
  format: yaml
  label: Wikisource Page content API
  slug: wikisource-page-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-page-content-api-openapi.yml
- filename: wikisource-reading-lists-api-openapi.yml
  format: yaml
  label: Wikisource Reading lists API
  slug: wikisource-reading-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-reading-lists-api-openapi.yml
- filename: wikisource-recommendation-api-openapi.yml
  format: yaml
  label: Wikisource Recommendation API
  slug: wikisource-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-recommendation-api-openapi.yml
- filename: wikisource-transforms-api-openapi.yml
  format: yaml
  label: Wikisource Transforms API
  slug: wikisource-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikisource/openapi/wikisource-transforms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:dns-admin@wikimedia.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wikisource.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 iodef "mailto:dns-admin@wikimedia.org"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mediawiki.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: wikisource.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: en.wikisource.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: www.mediawiki.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wikisource Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wikisource, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wikisource
provider_slug: wikisource
slug: wikisource-domain-security
source_filename: wikisource-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wikisource.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: en.wikisource.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: www.mediawiki.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\ndomains:\n- domain: wikisource.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mediawiki.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wikisource/security/wikisource-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Data
- Open Knowledge
- Literature
- Historical Documents
- Public Domain
- Transcription
- Primary Sources
- Non-Profit
- Open Source
---
