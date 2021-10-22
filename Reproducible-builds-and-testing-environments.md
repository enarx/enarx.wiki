### Hardware requirements for SGX
- Is there IPMI support on the NUC7CJYH?
  - There is a similar technology called Intel AMT ([ref1](http://blog.dustinkirkland.com/2013/12/why-i-returned-all-of-my-i3-intel-nucs.html), [ref2](https://www.intel.com/content/www/us/en/support/articles/000026592/technologies.html)) that is present on NUCs with `i5` Ivy Bridge processors. 
  - Running an [AMT check](https://github.com/mjg59/mei-amt-check) on the NUC7CJYH produces the result `Error: Management Engine refused connection. This probably means you don't have AMT`
- Are there other NUC models that support SGX2?
- Are SGX features accessible from a VM?
  - There is some [experimental support](https://01.org/intel-software-guard-extensions/sgx-virtualization) for this

### Testing static binary for SGX
- We need a Linux kernel with these patches: https://lkml.org/lkml/2019/10/28/772
- Fedora sources are here: https://src.fedoraproject.org/rpms/kernel/tree/master
- Possibility of using [NixOS](https://nixos.org/)?

## Setting up an SGX machine
- Run a recent kernel with SGX support compiled in
- Set the SGX device node permissions

```console
# groupadd -r sgx_prv
# cat > /etc/udev/rules.d/99-sgx.rules <<EOF
SUBSYSTEM=="misc", KERNEL=="sgx_provision", MODE="0660", GROUP="sgx_prv"
SUBSYSTEM=="misc", KERNEL=="sgx_enclave", MODE="0666"
EOF
```

## Setting up an SEV-SNP machine
- install an [SEV-SNP patched kernel](https://github.com/AMDESE/linux/tree/sev-snp-part2-v5)

```console
# dnf copr enable harald/kernel-snp 
# dnf install kernel{,-core,-modules}-5.14.0-0.rc2.28.sev.snp.part2.v5.fc34.x86_64
```

- Set SEV device node permissions

```console
# echo 'KERNEL=="sev", MODE="0666"' > /etc/udev/rules.d/50-sev.rules
```
- Increase the memlock limit for SEV keeps (need to pin a large number of pages)

```console
# echo '* - memlock 8388608' > /etc/security/limits.d/sev.conf
```
- Enable SEV

```console
# echo 'options kvm_amd sev=1' > /etc/modprobe.d/kvm-amd.conf
```
