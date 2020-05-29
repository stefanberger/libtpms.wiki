## Libtpms general testing

Libtpms is regularly tested with swtpm's test suite on the following platforms:
* Ubuntu 16.04 and 18.04 (Travis)
* Fedora 31 and more recent
* Cygwin
* BSDs: DragonflyBSD, OpenBSD, NetBSD, FreeBSD

## Windows Hardware Lab Kit Tests
The following matrix shows the test results using Windows HLK:

| HLK version         | Win Version  |  QEMU Version | TPM Interface | swtpm Version | libtpms Version | Failed Tests |
|---------------------|--------------|---------------|---------------|---------------|-----------------|--------------|
| HLK for Win 10 1909 | Win 10; 1909 | 5.0           | TIS           | 0.4 (dev)     | 0.7.2           | TPM Auxiliary Test: VerifySpecVersion<br>EKCertificate Tests: VerifyEkCertisKnownAuthority <br>Supplemental Tests: VerifyInterruptPresentAndUsed<br>Verify Existence And Device Requirements: VerifyTpm20Exists<br>TPM Based Virtual Smart Card Interface: NegativeTests|
| HLK for Win 10 1909 | Win 10; 1909 | 5.0           | TIS           | 0.4 (dev)     | 0.8.0(dev)      | TPM Auxiliary Test: VerifySpecVersion<br>EKCertificate Tests: VerifyEkCertisKnownAuthority <br>Supplemental Tests: VerifyInterruptPresentAndUsed<br>Verify Existence And Device Requirements: VerifyTpm20Exists<br>TPM Based Virtual Smart Card Interface: NegativeTests|

Tested by: Marek Kedzierski

Interpretation of test results:
| Failed Test                                       | Interpretation                                             |
|---------------------------------------------------|------------------------------------------------------------|
| TPM Auxiliary Test: VerifySpecVersion             | TPM 2.0 revisions do not match the one expected by HLK; this is not a TPM 2.0 functionality issue |
| EKCertificate Tests: VerifyEkCertisKnownAuthority | Software TPMs do not/cannot have a known CA like vendors of hardware TPMs use for TPM 2 certificates; this is not a TPM 2.0 functionality issue |
| Supplemental Tests: VerifyInterruptPresentAndUsed | Neither TIS nor CRB in QEMU use interrupts but polling instead; this is not a TPM 2.0 functionality issue |
| Verify Existence And Device Requirements: VerifyTpm20Exists | libtpms identifier is not known to HLK test suite; this is not a TPM 2.0 functionality issue |
| TPM Based Virtual Smart Card Interface: NegativeTests | Reason for failure unknown |