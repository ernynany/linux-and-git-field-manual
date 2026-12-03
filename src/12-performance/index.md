# Performance, monitoring & recovery


This chapter covers two things that look unrelated and are not: **why is this machine slow**, and **how do I get it back when it will not boot**. Both are what you are paid for on the days that matter, and neither is a long list of commands so much as a method for narrowing down a problem.

For the exams: LFCS tests resource monitoring and process management under Essential Commands and Operations and Deployment. **RHCSA's recovery content is explicit and heavily weighted**: "boot systems into different targets manually", "interrupt the boot process in order to gain access to a system", "identify CPU/memory intensive processes and kill processes", "adjust process scheduling". The root-password reset in particular appears on almost every RHCSA attempt, and candidates who have never practised it lose the marks.

Two principles worth stating before the detail.

**Measure before you tune.** Almost every "performance fix" applied without a measurement is either irrelevant or harmful. The sections below give you the measurement for each resource first and the knob second, deliberately.

**A backup you have never restored is not a backup.** The restore is the product; the copy is just a step towards it. The backup section insists on this because it is the single most expensive lesson in system administration.

## In this chapter

- [Performance methodology](01-performance-methodology.md)
- [CPU](02-cpu.md)
- [Memory](03-memory.md)
- [Disk I/O](04-disk-i-o.md)
- [Network performance](05-network-performance.md)
- [Resource control with cgroups](06-resource-control-with-cgroups.md)
- [tuned and kernel tuning](07-tuned-and-kernel-tuning.md)
- [Backups](08-backups.md)
- [System recovery](09-system-recovery.md)
- [Performance and recovery self-test](10-performance-and-recovery-self-test.md)
