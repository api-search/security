---
api_specs:
- filename: wikivoyage-edit-api-openapi.yml
  format: yaml
  label: Wikivoyage Edit API
  slug: wikivoyage-edit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-edit-api-openapi.yml
- filename: wikivoyage-files-api-openapi.yml
  format: yaml
  label: Wikivoyage Files API
  slug: wikivoyage-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-files-api-openapi.yml
- filename: wikivoyage-history-api-openapi.yml
  format: yaml
  label: Wikivoyage History API
  slug: wikivoyage-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-history-api-openapi.yml
- filename: wikivoyage-links-api-openapi.yml
  format: yaml
  label: Wikivoyage Links API
  slug: wikivoyage-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-links-api-openapi.yml
- filename: wikivoyage-pages-api-openapi.yml
  format: yaml
  label: Wikivoyage Pages API
  slug: wikivoyage-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-pages-api-openapi.yml
- filename: wikivoyage-query-api-openapi.yml
  format: yaml
  label: Wikivoyage Query API
  slug: wikivoyage-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-query-api-openapi.yml
- filename: wikivoyage-revisions-api-openapi.yml
  format: yaml
  label: Wikivoyage Revisions API
  slug: wikivoyage-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-revisions-api-openapi.yml
- filename: wikivoyage-search-api-openapi.yml
  format: yaml
  label: Wikivoyage Search API
  slug: wikivoyage-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-search-api-openapi.yml
- filename: wikivoyage-transforms-api-openapi.yml
  format: yaml
  label: Wikivoyage Transforms API
  slug: wikivoyage-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wikivoyage/openapi/wikivoyage-transforms-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:dns-admin@wikimedia.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wikivoyage.org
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
  host: www.wikivoyage.org
  hsts: true
  hsts_max_age: 106384710
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 18:11:15 2027 GMT
  host: en.wikivoyage.org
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
name: Wikivoyage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wikivoyage, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Wikivoyage
provider_slug: wikivoyage
slug: wikivoyage-domain-security
source_filename: wikivoyage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wikivoyage.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: en.wikivoyage.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\n- host: www.mediawiki.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:11:15 2027 GMT\n  hsts: true\n  hsts_max_age: 106384710\ndomains:\n- domain: wikivoyage.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: mediawiki.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:dns-admin@wikimedia.org\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wikivoyage/security/wikivoyage-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Open Data
- Public APIs
- Open Knowledge
- Travel Guide
- Tourism
- Media Wiki
- Non-Profit
---
