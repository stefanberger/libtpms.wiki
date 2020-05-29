## Windows Hardware Lab Kit Tests

| HLK version         | Win Version  |  QEMU Version | TPM Interface | swtpm Version | libtpms Version | Failed Tests |
|---------------------|--------------|---------------|---------------|---------------|-----------------|--------------|
| HLK for Win 10 1909 | Win 10; 1909 | 5.0           | TIS           | 0.4 (dev)     | 0.7.2           | TPM Auxiliary Test: VerifySpecVersion<br>EKCertificate Tests: VerifyEkCertisKnownAuthority <br>Supplemental Tests: VerifyInterruptPresentAndUsed<br>Verify Existence And Device Requirements: VerifyTpm20Exists<br>TPM Based Virtual Smart Card Interface: NegativeTests|
| HLK for Win 10 1909 | Win 10; 1909 | 5.0           | TIS           | 0.4 (dev)     | 0.8.0(dev)      | TPM Auxiliary Test: VerifySpecVersion<br>EKCertificate Tests: VerifyEkCertisKnownAuthority <br>Supplemental Tests: VerifyInterruptPresentAndUsed<br>Verify Existence And Device Requirements: VerifyTpm20Exists<br>TPM Based Virtual Smart Card Interface: NegativeTests|

Tested by: Marek Kedzierski