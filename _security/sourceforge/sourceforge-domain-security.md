---
api_specs:
- filename: sourceforge-admin-api-openapi.yml
  format: yaml
  label: SourceForge Admin API
  slug: sourceforge-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-admin-api-openapi.yml
- filename: sourceforge-blog-api-openapi.yml
  format: yaml
  label: SourceForge Blog API
  slug: sourceforge-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-blog-api-openapi.yml
- filename: sourceforge-discussion-api-openapi.yml
  format: yaml
  label: SourceForge Discussion API
  slug: sourceforge-discussion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-discussion-api-openapi.yml
- filename: sourceforge-projects-api-openapi.yml
  format: yaml
  label: SourceForge Projects API
  slug: sourceforge-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-projects-api-openapi.yml
- filename: sourceforge-tracker-api-openapi.yml
  format: yaml
  label: SourceForge Tracker API
  slug: sourceforge-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-tracker-api-openapi.yml
- filename: sourceforge-users-api-openapi.yml
  format: yaml
  label: SourceForge Users API
  slug: sourceforge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-users-api-openapi.yml
- filename: sourceforge-wikis-api-openapi.yml
  format: yaml
  label: SourceForge Wikis API
  slug: sourceforge-wikis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sourceforge/openapi/sourceforge-wikis-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:siteops@slashdotmedia.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sourceforge.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 12:48:28 2027 GMT
  host: sourceforge.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SourceForge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SourceForge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SourceForge
provider_slug: sourceforge
slug: sourceforge-domain-security
source_filename: sourceforge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sourceforge.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 12:48:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sourceforge.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:siteops@slashdotmedia.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sourceforge/security/sourceforge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Open Source
- Developer Tools
- Project Management
- Code Hosting
- Collaboration
---
