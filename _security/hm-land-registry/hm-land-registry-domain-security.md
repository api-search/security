---
api_specs:
- filename: hm-land-registry-application-information-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Business Gateway API
  slug: hm-land-registry-business-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-application-information-api-api-openapi.yml
- filename: hm-land-registry-application-information-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Application information API
  slug: hm-land-registry-application-information-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-application-information-api-api-openapi.yml
- filename: hm-land-registry-attach-a-document-api-openapi.yml
  format: yaml
  label: HM Land Registry Attach a document API
  slug: hm-land-registry-attach-a-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-attach-a-document-api-openapi.yml
- filename: hm-land-registry-attach-a-message-api-openapi.yml
  format: yaml
  label: HM Land Registry Attach a message API
  slug: hm-land-registry-attach-a-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-attach-a-message-api-openapi.yml
- filename: hm-land-registry-datasets-api-openapi.yml
  format: yaml
  label: HM Land Registry Datasets API
  slug: hm-land-registry-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-datasets-api-openapi.yml
- filename: hm-land-registry-download-a-document-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Download a document API
  slug: hm-land-registry-download-a-document-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-download-a-document-api-api-openapi.yml
- filename: hm-land-registry-draft-titles-api-openapi.yml
  format: yaml
  label: HM Land Registry Draft Titles API
  slug: hm-land-registry-draft-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-draft-titles-api-openapi.yml
- filename: hm-land-registry-ecd-api-openapi.yml
  format: yaml
  label: HM Land Registry ECD API
  slug: hm-land-registry-ecd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-ecd-api-openapi.yml
- filename: hm-land-registry-notifications-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Notifications API
  slug: hm-land-registry-notifications-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-notifications-api-api-openapi.yml
- filename: hm-land-registry-official-search-of-whole-with-data-api-openapi.yml
  format: yaml
  label: HM Land Registry Official Search of Whole with Data API
  slug: hm-land-registry-official-search-of-whole-with-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-official-search-of-whole-with-data-api-openapi.yml
- filename: hm-land-registry-registered-proprietor-names-api-openapi.yml
  format: yaml
  label: HM Land Registry Registered Proprietor Names API
  slug: hm-land-registry-registered-proprietor-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-registered-proprietor-names-api-openapi.yml
- filename: hm-land-registry-send-a-document-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Send a document API
  slug: hm-land-registry-send-a-document-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-send-a-document-api-api-openapi.yml
- filename: hm-land-registry-submit-an-application-api-api-openapi.yml
  format: yaml
  label: HM Land Registry Submit an application API
  slug: hm-land-registry-submit-an-application-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-submit-an-application-api-api-openapi.yml
- filename: hm-land-registry-title-api-openapi.yml
  format: yaml
  label: HM Land Registry Title API
  slug: hm-land-registry-title-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-title-api-openapi.yml
- filename: hm-land-registry-titles-api-openapi.yml
  format: yaml
  label: HM Land Registry Titles API
  slug: hm-land-registry-titles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hm-land-registry/openapi/hm-land-registry-titles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - www-cdn.production.govuk.service.gov.uk.
  - www-gov-uk.map.fastly.net.
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: www.gov.uk
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: data.gov.uk
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun  8 09:51:10 2027 GMT
  host: www.gov.uk
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  8 23:59:59 2027 GMT
  host: landregistry.data.gov.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: businessgateway.landregistry.gov.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1130)'
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HM Land Registry Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HM Land Registry, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: HM Land Registry
provider_slug: hm-land-registry
slug: hm-land-registry-domain-security
source_filename: hm-land-registry-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 09:51:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: landregistry.data.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  8 23:59:59 2027 GMT\n  hsts: false\n- host: businessgateway.landregistry.gov.uk\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    in certificate chain (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: www.gov.uk\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - www-cdn.production.govuk.service.gov.uk.\n  - www-gov-uk.map.fastly.net.\n  spf: false\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: data.gov.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hm-land-registry/security/hm-land-registry-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Real Estate
- United Kingdom
- Land Registry
- Open Data
- Title
- Conveyancing
- Property Records
- Price Paid Data
- Linked Data
- Geospatial
- Government
- PropTech
---
