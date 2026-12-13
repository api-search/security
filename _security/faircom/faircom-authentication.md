---
anonymous_access: false
api_key_in: []
auth_types: []
description: Client certificate authentication (mutual TLS) is used for authenticating to FairCom servers.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Faircom Authentication
name_suffix: Authentication
oauth_flows: []
overview: Faircom declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Faircom
provider_slug: faircom
scheme_count: 1
schemes:
- evidence: Allow x509 client certificates for database authentication
  how_to_obtain: Create a client certificate (and optional private key) with createclientcert.py, then configure it via the CTSSL_CLIENT_CERTIFICATE environment variable or ctSetCommProtocolOption calls.
  name: clientCertificate
  type: mtls
slug: faircom-authentication
source_filename: faircom-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/enable-client-certificate-authentication
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/enable-client-certificate-authentication\nsources:\n- https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/enable-client-certificate-authentication\n- https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/client-authentication-in-a-cli-tool\n- https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/use-client-authentication-in-client-software\n- https://documentation.faircom.com/en_US/faircom-standalone-sql/application-data-setup\ndescription: Client certificate authentication (mutual TLS) is used for authenticating to FairCom servers.\nschemes:\n- type: mtls\n  name: clientCertificate\n  evidence: Allow x509 client certificates for database authentication\n  how_to_obtain: Create a client certificate (and\
  \ optional private key) with createclientcert.py, then configure it via the CTSSL_CLIENT_CERTIFICATE\n    environment variable or ctSetCommProtocolOption calls.\ndocs: https://documentation.faircom.com/en_US/tls-configuration-for-isam-sql-and-cli-tools/enable-client-certificate-authentication\n"
source_yaml_url: https://artifacts.apis.io/faircom/authentication/faircom-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Data Integration
- Enterprise Software
- Real-Time Analytics
- Cloud
---
