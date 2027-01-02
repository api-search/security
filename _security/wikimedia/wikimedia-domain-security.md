---
api_specs:
- filename: wikimedia-articles-api-openapi.yml
  format: yaml
  label: Wikimedia Articles API
  slug: wikimedia-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-articles-api-openapi.yml
- filename: wikimedia-batches-api-openapi.yml
  format: yaml
  label: Wikimedia Batches API
  slug: wikimedia-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-batches-api-openapi.yml
- filename: wikimedia-citation-api-openapi.yml
  format: yaml
  label: Wikimedia Citation API
  slug: wikimedia-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-citation-api-openapi.yml
- filename: wikimedia-codes-api-openapi.yml
  format: yaml
  label: Wikimedia Codes API
  slug: wikimedia-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-codes-api-openapi.yml
- filename: wikimedia-languages-api-openapi.yml
  format: yaml
  label: Wikimedia Languages API
  slug: wikimedia-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-languages-api-openapi.yml
- filename: wikimedia-math-api-openapi.yml
  format: yaml
  label: Wikimedia Math API
  slug: wikimedia-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-math-api-openapi.yml
- filename: wikimedia-mobile-api-openapi.yml
  format: yaml
  label: Wikimedia Mobile API
  slug: wikimedia-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-mobile-api-openapi.yml
- filename: wikimedia-namespaces-api-openapi.yml
  format: yaml
  label: Wikimedia Namespaces API
  slug: wikimedia-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-namespaces-api-openapi.yml
- filename: wikimedia-offline-api-openapi.yml
  format: yaml
  label: Wikimedia Offline API
  slug: wikimedia-offline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-offline-api-openapi.yml
- filename: wikimedia-page-content-api-openapi.yml
  format: yaml
  label: Wikimedia Page content API
  slug: wikimedia-page-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-page-content-api-openapi.yml
- filename: wikimedia-projects-api-openapi.yml
  format: yaml
  label: Wikimedia Projects API
  slug: wikimedia-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-projects-api-openapi.yml
- filename: wikimedia-reading-lists-api-openapi.yml
  format: yaml
  label: Wikimedia Reading lists API
  slug: wikimedia-reading-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-reading-lists-api-openapi.yml
- filename: wikimedia-recommendation-api-openapi.yml
  format: yaml
  label: Wikimedia Recommendation API
  slug: wikimedia-recommendation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-recommendation-api-openapi.yml
- filename: wikimedia-snapshots-api-openapi.yml
  format: yaml
  label: Wikimedia Snapshots API
  slug: wikimedia-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-snapshots-api-openapi.yml
- filename: wikimedia-structured-contents-api-openapi.yml
  format: yaml
  label: Wikimedia Structured Contents API
  slug: wikimedia-structured-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-structured-contents-api-openapi.yml
- filename: wikimedia-structured-snapshots-api-openapi.yml
  format: yaml
  label: Wikimedia Structured Snapshots API
  slug: wikimedia-structured-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-structured-snapshots-api-openapi.yml
- filename: wikimedia-talk-pages-api-openapi.yml
  format: yaml
  label: Wikimedia Talk pages API
  slug: wikimedia-talk-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-talk-pages-api-openapi.yml
- filename: wikimedia-transforms-api-openapi.yml
  format: yaml
  label: Wikimedia Transforms API
  slug: wikimedia-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-transforms-api-openapi.yml
- filename: wikimedia-wikidata-api-openapi.yml
  format: yaml
  label: Wikimedia Wikidata API
  slug: wikimedia-wikidata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikimedia/openapi/wikimedia-wikidata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:dns-admin@wikimedia.org"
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
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 iodef "mailto:dns-admin@wikimedia.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wikipedia.org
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
  host: www.mediawiki.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: en.wikipedia.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: api.enterprise.wikimedia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wikimedia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wikimedia, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wikimedia
provider_slug: wikimedia
slug: wikimedia-domain-security
source_filename: wikimedia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mediawiki.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: en.wikipedia.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: api.enterprise.wikimedia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mediawiki.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wikipedia.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wikimedia/security/wikimedia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wikipedia
- Wikimedia
- Encyclopedia
- Open Knowledge
- Content
- Search
- Reference
---
