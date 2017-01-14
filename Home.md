Welcome to the libtpms wiki!

### Note about the TPM 2 preview branches

The TPM 2 preview branches provide TPM 2 support for libtpms. They are experimental in so far as backwards compatibility of the state the TPM 2 writes into its NVRAM file may not be maintained and thus the state written with one version of a preview branch may not be readable by another version. Also, an attempt to convert the code to write the NVRAM state in big endian format has currently been abandoned due to the many changes on that layer between versions.


### To-do list

- general: possibly an API for setting logging level; default log level 0 shows nothing; loglevel 'n' on TPM 1.2 code shows debugging output lines with 'n-1' spaces of indentation so that level 1 shows every non-indented line, level 2 shows every line indented by 1 space etc.; allow user to have library further indent debugging output, e.g., additional indentation of 'm' means all debugging output will indented by m _additional_ spaces; not much debugging possible on TPM 2 since code contains practically no debugging statements; TPMLIB_SetDebug(int fd, unsigned level,unsigned additional_indent)
- TPM2: store NVRAM in (canonical) Big or Little Endian format; preference on Big Endian due to QEMU
- TPM2: to be able to migrate the state of the TPM, the equivalents of TPM 1.2 permanent, savestate, and volatile state need to be written and read by the TPM 2 code
- TPM2: the libtpms API calls need to all be fully supported in the TPM 2 case
