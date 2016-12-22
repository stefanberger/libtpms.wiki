Welcome to the libtpms wiki!

### Note about the TPM 2 preview branches

The TPM 2 preview branches provide TPM 2 support for libtpms. They are experimental in so far as backwards compatibility of the state the TPM 2 writes into its NVRAM file may not be maintained and thus the state written with one version of a preview branch may not be readable by another version. Also, an attempt to convert the code to write the NVRAM state in big endian format has been abandoned due to the many changes on that layer between versions.
