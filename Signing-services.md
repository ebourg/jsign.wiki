Here is an overview of the cloud signing services available:

### AWS KMS

https://aws.amazon.com/kms/pricing/

* $1/month/key
* RSA 2048: $0.03 per 10000 requests
* HSM RSA 3072/4096, EC: $0.15 per 10000 requests
* Key only, no certificate stored
* Supported by Jsign


### Azure Artifact Signing

Formerly known as Azure Trusted Signing.

https://azure.microsoft.com/en-us/pricing/details/artifact-signing/

* **Basic**: $9.99/month for 5000 signatures, and then $0.005 per signature. 1 certificate profile of each type
* **Premium**: $99.99/month for 100000 signatures, and then $0.005 per signature. 10 certificate profiles of each type
* Automatic certificate renewal
* Supported by Jsign
* Not compatible with jarsigner (root certificate not recognized, see https://github.com/openjdk/jdk/pull/23360)
* No EV certificates
* Only for organizations in the United States, Canada, the European Union, the United Kingdom, Australia, New Zealand, Japan, South Korea, Singapore, Switzerland, Norway and Israel, and for individual developers in the United States and Canada
* Requires a paid Azure subscription (free, trial and sponsored subscriptions are not accepted)


### Azure Key Vault

https://azure.microsoft.com/en-us/pricing/details/key-vault/

* HSM RSA 2048 key: $1/month + $0.03 per 10000 transactions
* HSM RSA 3072/4096, EC: $5/month + $0.15 per 10000 transactions
* Certificate stored online
* GlobalSign issues [OV and EV certificates for Azure Key Vault](https://support.globalsign.com/code-signing/code-signing/code-signing-certificate-setup-azure-key-vault) (RSA-HSM 4096 keys): $529/year for OV, $669/year for EV
* Supported by Jsign


### Certum

https://shop.certum.eu/data-safety/code-signing-certificates.html

* OV Open Source: 49€/year, 5000 signatures/month
* OV: 209€ for 1 year, 319€ for 2 years (160€/year) or 419€ for 3 years (140€/year), 5000 signatures/month
* EV: 379€ for 1 year, 599€ for 2 years (300€/year) or 825€ for 3 years (275€/year), 5000 signatures/month
* Lower prices are available from resellers, for example SSLmentor:
  * [OV](https://www.sslmentor.fr/certum/certumcodecloud): 155€ for 1 year, 244€ for 2 years (122€/year) or 297€ for 3 years (99€/year)
  * [OV for individual developers](https://www.sslmentor.fr/certum/certumcodecloudindividual): 117€ for 1 year, 218€ for 2 years (109€/year) or 291€ for 3 years (97€/year)
  * [EV](https://www.sslmentor.fr/certum/certumcodecloudev): 259€ for 1 year, 448€ for 2 years (224€/year) or 591€ for 3 years (197€/year)
* Supported by Jsign (since version 8.0)


### DigiCert KeyLocker

https://www.digicert.com/signing/compare-code-signing-certificates

* OV: $83/month for 1000 signatures per year
* EV: $106/month for 1000 signatures per year
* Certificate stored online
* Supported by Jsign


### Google Cloud KMS

https://cloud.google.com/kms/pricing

* HSM RSA 2048: $1/month + $0.03 per 10000 operations 
* HSM RSA 3072/4096, EC: $2.5/month + $0.15 per 10000 transactions
* Key only, no certificate stored
* Supported by Jsign


### Oracle Cloud

https://www.oracle.com/cloud/price-list/#key-management

* HSM protected Keys: 20 free keys + $0.5334/key/month
* Key only, no certificate stored
* Supported by Jsign


### OVHcloud KMS

https://www.ovhcloud.com/en/identity-security-operations/key-management-service/

* Software protected keys: 0.06€/key/month
* HSM protected keys: 1€/key/month
* Unlimited API calls
* Key only, no certificate stored
* Supported by Jsign


### Scaleway Key Manager

https://www.scaleway.com/en/pricing/security-and-account/

* Software protected keys: 0.06€/key version/month + 0.03€ per 10000 requests
* HSM protected keys: 0.85€/key version/month + 0.03€ per 10000 requests
* Key only, no certificate stored
* Supported by Jsign


### SignPath

https://signpath.io

* Free for open source projects through the [SignPath Foundation](https://signpath.org) (the certificate is issued in the name of the foundation)
* Commercial plans: price on request, the certificate is purchased separately from a certificate authority (the key and the CSR are generated on the SignPath HSM)
* Certificate stored online
* Supported by Jsign


### SSL.com eSigner

https://www.ssl.com/guide/esigner-pricing-for-code-signing/

* OV: $20/month for 20 signatures (or $180/year), and then $1 per signature. Higher tiers up to $250/month for 1000 signatures
* EV: $100/month for 10 signatures (or $900/year), and then $10 per signature. Higher tiers up to $1500/month for 10000 signatures
* Supported by Jsign
