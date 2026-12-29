# CNVS Documents Directory

This directory contains the current publications on Closed Native Verification Systems (CNVS), the General Epistemic Dispersion Theory (GEDT) and Golden Protocol Nexus. Each PDF is accompanied by an OpenTimestamps receipt and an image showing its SHA-256 digest.

## Contents

1. **[Closed Native Verification Systems (CNVS): An Integrated Theoretical and Architectural Synthesis](./Closed_Native_Verification_Systems_%28CNVS%29_An_Integrated_Theoretical_and_Architectural_Synthesis.pdf)**
   - Brings together the formal model, the distributed verification architecture and the results of the executable Monte Carlo tests.
   - [OpenTimestamps receipt](./Closed_Native_Verification_Systems_%28CNVS%29_An_Integrated_Theoretical_and_Architectural_Synthesis.pdf.ots) · [PDF hash image](./SHA256_code_Closed_Native_Verification_Systems_%28CNVS%29_An_Integrated_Theoretical_and_Architectural_Synthesis.png)

2. **[Closed Native Verification Systems: Formal Mathematical Synthesis (v7.0)](./CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.pdf)**
   - Defines the CNVS verification model and states the assumptions and result of the Emergent Security Scaling Theorem.
   - [OpenTimestamps receipt](./CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.pdf.ots) · [PDF hash image](./SHA256_code_CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.png)

3. **[CNVS Technical Document (v4.0)](./CNVS_Technical_Document.pdf)**
   - Describes how to construct the measurement grid, recursively decompose an instance and define terminal selectors.
   - [OpenTimestamps receipt](./CNVS_Technical_Document.pdf.ots) · [PDF hash image](./SHA256_code_CNVS_Technical_Document.png)

4. **[The Theory of CNVS, Extended Monograph](./The_Theory_of_CNVS%2C_extended_monograph.pdf)**
   - Traces the development of the theory and explains the design of the local and global verification stages.
   - [OpenTimestamps receipt](./The_Theory_of_CNVS%2C_extended_monograph.pdf.ots) · [PDF hash image](./SHA256_code_The_Theory_of_CNVS%2C_extended_monograph.png)

5. **[The General Epistemic Dispersion Theory (v6.2)](./The_General_Epistemic_Dispersion_Theory_ENG_6.2.pdf)**
   - Studies when structural information is sufficient to verify a global property and how much information is needed to reconstruct a configuration.
   - [OpenTimestamps receipt](./The_General_Epistemic_Dispersion_Theory_ENG_6.2.pdf.ots) · [PDF hash image](./SHA256_code_The_General_Epistemic_Dispersion_Theory_ENG_6.2.png)

6. **[Golden Protocol Nexus, Architectural Framework (v6.6)](./Golden_Protocol_Nexus_Architectural_Framework_v6.6.pdf)**
   - Applies CNVS and GEDT to the verification of reserves and the transfer of custody-backed ownership.
   - [OpenTimestamps receipt](./Golden_Protocol_Nexus_Architectural_Framework_v6.6.pdf.ots) · [PDF hash image](./SHA256_code_Golden_Protocol_Nexus_Architectural_Framework_v6.6.png)

Earlier editions and supporting files are in the [archive](./archive/). The [Monte Carlo reports](../CNVS-MTC-data-room/reports/README.md) have a separate index.

## SHA-256 checksums

Each digest below was calculated from the bytes of the file named on the same line. The PNG displays the PDF digest and also has its own file checksum. To verify all 18 files, run this command from the `documents/` directory in a shell with `sha256sum`.

```sh
sha256sum --check <<'SHA256SUMS'
7bf14bc448013cad7eda16ec5377da9783c4d63831716864f85d852c31f235fa  Closed_Native_Verification_Systems_(CNVS)_An_Integrated_Theoretical_and_Architectural_Synthesis.pdf
cc5d9836cdcccad0d88791bfbe6e21cbb8347b0b2f4620aec3cc0887d46f3f8a  Closed_Native_Verification_Systems_(CNVS)_An_Integrated_Theoretical_and_Architectural_Synthesis.pdf.ots
1f6f2c227d119d9ac4637cb51f0de01caa8b013662334aab83f33c8acd604743  SHA256_code_Closed_Native_Verification_Systems_(CNVS)_An_Integrated_Theoretical_and_Architectural_Synthesis.png
c38e9d573b41b7b6d9fe6de5fe3e1a1968dcd462462d368f65110cd1ebf163bd  CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.pdf
3458155822f80c415236d4f22e32e3390218f3756801cab69210944bafd94704  CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.pdf.ots
6725f8639160a5ae517a69ef4d2f76d7bcce3d6eb94e88ac6614cfaf47cab740  SHA256_code_CNVS_Complete_Formal_Theory_and_Emergent_Security_Theorem_v7.0.png
deb3f9896be7315b1d0456277ec092485c5a4b1afca4fbd74f35e0d57db15789  CNVS_Technical_Document.pdf
2d9b25cf2354357891268cefe7f2afbbaaf9358b342717327958f76594939bc0  CNVS_Technical_Document.pdf.ots
22ccd9742fde6980769ff119d4c2806078aaaa483c27cb9fa63355e2a797abf5  SHA256_code_CNVS_Technical_Document.png
6bd309186653878f9a5504e6b92aeca80874de5cae44a78641adc1ad5e6a3263  The_Theory_of_CNVS,_extended_monograph.pdf
e5f62b38f6d6045cd87e6da45e3810e28b65537500b46f9b7ffdad9098aa4e07  The_Theory_of_CNVS,_extended_monograph.pdf.ots
77f4bcbfe38456109b86865c4d1529d5d165eb2608a7b56307f4aea26919fcdd  SHA256_code_The_Theory_of_CNVS,_extended_monograph.png
c3e731df492682f78eb369b25d7c46553a24d694f5eb082ca80841d1d6ac504c  The_General_Epistemic_Dispersion_Theory_ENG_6.2.pdf
48e1545c8082d35327bb6c6ca2319c82e12812b77eaa8f19110b98d7b28b1e08  The_General_Epistemic_Dispersion_Theory_ENG_6.2.pdf.ots
2906765cb175b40a4360354a69c379236e785883fe59ac0a10078edefd86cc4c  SHA256_code_The_General_Epistemic_Dispersion_Theory_ENG_6.2.png
0c86a0d2b50a034cada033ddefa57e255e40c6f1b1a7111d15818ca2e70f6ba2  Golden_Protocol_Nexus_Architectural_Framework_v6.6.pdf
3b2fb4f3787354df356a7a37dd05f845043c315477507eff181dd8280d94d239  Golden_Protocol_Nexus_Architectural_Framework_v6.6.pdf.ots
2702e649e152e99cb0bec767e4077d01829e97160fc97f1be8a00958a463a975  SHA256_code_Golden_Protocol_Nexus_Architectural_Framework_v6.6.png
SHA256SUMS
```

## Licensing

See the [repository license](../license) and the notices in each publication.
