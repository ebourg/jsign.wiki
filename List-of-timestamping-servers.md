List of public timestamping servers usable for code signing (tested in December 2026).

| Authority  | URL | Authenticode | RFC 3161 | Key | Hash | Notes |
|------------|-----|:------------:|:--------:|:---:|:----:|-------|
| Certum     | http://time.certum.pl | ✅ | ✅ | RSA 4096 | SHA-384 | |
| DigiCert   | http://timestamp.digicert.com | ✅ | ✅ | RSA 4096 | Same as the request | |
| Sectigo    | http://timestamp.sectigo.com<br><http://timestamp.comodoca.com><br><http://timestamp.entrust.net> | ✅ | ✅ | RSA 4096 | SHA-384 | Limited to 1 request every 3 seconds |
| Sectigo    | http://timestamp.sectigo.com/authenticode<br><http://timestamp.comodoca.com/authenticode> | ✅ | ❌ | RSA 4096 | SHA-384 | Limited to 1 request every 3 seconds |
| GlobalSign | http://timestamp.globalsign.com/?signature=sha2 | ✅ | ❌ | RSA 3072 | SHA-384 | |
| GlobalSign | http://timestamp.globalsign.com/tsa/r6advanced1<br><http://timestamp.globalsign.com/tsa/advanced><br><http://rfc3161timestamp.globalsign.com/advanced> | ❌ | ✅ | RSA 3072 | SHA-384 | |
| IdenTrust  | http://timestamp.identrust.com | ❌ | ✅ | RSA 4096 | SHA-256 | |
| Microsoft  | http://timestamp.acs.microsoft.com | ❌ | ✅ | RSA 4096 | Same as the request | Not trusted by Java, unsuitable for timestamping JAR files |
| QuoVadis   | http://tsa.quovadisglobal.com/TSS/HttpTspServer<br><http://tsa01.quovadisglobal.com/TSS/HttpTspServer><br><http://ts.quovadisglobal.com/ch> | ❌ | ✅ | RSA 3072 | SHA-256 | DigiCert Switzerland |
| QuoVadis   | http://ts.quovadisglobal.com/eu | ❌ | ✅ | RSA 3072 | SHA-256 | DigiCert Europe (Netherlands) |
| SSL.com    | http://ts.ssl.com | ❌ | ✅ | EC&nbsp;P-256 | SHA-256 | |
| SSL.com    | http://ts.ssl.com/legacy | ❌ | ✅ | RSA 3072 | SHA-256 | |
| ai.moda    | https://rfc3161.ai.moda/microsoft | ❌ | ✅ | Variable | Variable | Proxy to several timestamping authorities trusted by Windows |
| Apple      | http://timestamp.apple.com/ts01 | ❌ | ✅ | RSA 2048 | SHA-1 | Not trusted by Windows, used by the `codesign` tool on macOS |
