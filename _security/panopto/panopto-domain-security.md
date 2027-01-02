---
api_specs:
- filename: panopto-accessibility-api-openapi.yml
  format: yaml
  label: Panopto Accessibility API
  slug: panopto-accessibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-accessibility-api-openapi.yml
- filename: panopto-auth-api-openapi.yml
  format: yaml
  label: Panopto Auth API
  slug: panopto-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-auth-api-openapi.yml
- filename: panopto-captionproviders-api-openapi.yml
  format: yaml
  label: Panopto CaptionProviders API
  slug: panopto-captionproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-captionproviders-api-openapi.yml
- filename: panopto-folders-api-openapi.yml
  format: yaml
  label: Panopto Folders API
  slug: panopto-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-folders-api-openapi.yml
- filename: panopto-groups-api-openapi.yml
  format: yaml
  label: Panopto Groups API
  slug: panopto-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-groups-api-openapi.yml
- filename: panopto-playlists-api-openapi.yml
  format: yaml
  label: Panopto Playlists API
  slug: panopto-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-playlists-api-openapi.yml
- filename: panopto-remoterecorderapi-api-openapi.yml
  format: yaml
  label: Panopto RemoteRecorderAPI API
  slug: panopto-remoterecorderapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-remoterecorderapi-api-openapi.yml
- filename: panopto-remoterecorders-api-openapi.yml
  format: yaml
  label: Panopto RemoteRecorders API
  slug: panopto-remoterecorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-remoterecorders-api-openapi.yml
- filename: panopto-reports-api-openapi.yml
  format: yaml
  label: Panopto Reports API
  slug: panopto-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-reports-api-openapi.yml
- filename: panopto-scheduledrecordings-api-openapi.yml
  format: yaml
  label: Panopto ScheduledRecordings API
  slug: panopto-scheduledrecordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-scheduledrecordings-api-openapi.yml
- filename: panopto-searchindexsyncupdates-api-openapi.yml
  format: yaml
  label: Panopto SearchIndexSyncUpdates API
  slug: panopto-searchindexsyncupdates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-searchindexsyncupdates-api-openapi.yml
- filename: panopto-sessions-api-openapi.yml
  format: yaml
  label: Panopto Sessions API
  slug: panopto-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-sessions-api-openapi.yml
- filename: panopto-streams-api-openapi.yml
  format: yaml
  label: Panopto Streams API
  slug: panopto-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-streams-api-openapi.yml
- filename: panopto-tags-api-openapi.yml
  format: yaml
  label: Panopto Tags API
  slug: panopto-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-tags-api-openapi.yml
- filename: panopto-users-api-openapi.yml
  format: yaml
  label: Panopto Users API
  slug: panopto-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-users-api-openapi.yml
- filename: panopto-xfpuserprofiles-api-openapi.yml
  format: yaml
  label: Panopto XfpUserProfiles API
  slug: panopto-xfpuserprofiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panopto/openapi/panopto-xfpuserprofiles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "sectigo.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "amazonaws.com"
  - 0 issuewild "amazontrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: panopto.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: panopto.com)
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 27 05:32:06 2027 GMT
  host: www.panopto.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 14 16:08:39 2027 GMT
  host: support.panopto.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: <panoptoserverurl>(i.e. example.hosted.panopto.com)
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Panopto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Panopto, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Panopto
provider_slug: panopto
slug: panopto-domain-security
source_filename: panopto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.panopto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 05:32:06 2027 GMT\n  hsts: false\n- host: support.panopto.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 16:08:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: <panoptoserverurl>(i.e. example.hosted.panopto.com)\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: panopto.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"amazonaws.com\"\n  - 0 issuewild \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - cisco\n  - facebook\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: panopto.com)\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/panopto/security/panopto-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Video Management
- Education Technology
- Enterprise Video
- Recording
- LMS
- Video Analytics
- Content Management
---
