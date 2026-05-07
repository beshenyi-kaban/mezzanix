# mezzanix

CLO (Collateralized Loan Obligation) waterfall, OC/IC compliance, reinvestment
and trustee-report engine.  Implemented in IBM Enterprise PL/I for z/OS.

`mezzanix` is the deal-administration core used by a fund administrator to:

* ingest a daily / monthly broadly-syndicated-loan asset tape (CSV / fixed
  width) into the collateral master;
* compute interest accrual on the underlying loans (Act/360 LIBOR / SOFR
  legacy + spread, with floors);
* run the indenture compliance suite — overcollateralization (OC) tests,
  interest-coverage (IC) tests, weighted-average-spread (WAS),
  weighted-average-life (WAL), CCC concentration & excess-CCC haircut,
  diversity score, S&P CDO-Monitor recovery rates;
* run the **payment-date waterfall** (interest waterfall and principal
  waterfall) as defined in the indenture, including manager fees, trustee
  fees, hedge counterparty payments, deferred-interest tranches and the
  equity / subordinated-note residual;
* evaluate event-of-default (EoD) triggers and acceleration;
* manage the reinvestment-period state machine and post-reinvestment
  amortisation rules;
* produce the trustee monthly note-holder report and a flat journal feed
  for the corporate general ledger.

### Layout

```
src/        PL/I source modules and INCLUDE members
jcl/        z/OS JCL for monthly determination + payment date
tests/      driver test programs (run under PLITEST)
docs/       indenture-mapping notes
data/       sample asset tape + reference data
```

### Build

The repository builds cleanly with IBM Enterprise PL/I 5.3 + Binder; a
GnuCOBOL-style portable build is **not** supported (we use SAA PL/I LE
condition handling and several compiler-specific preprocessor builtins).

```
make compile     # compiles every src/*.pli into LOADLIB
make link        # binds the MZNMAIN driver
make test        # runs tests/*.pli against data/sample
```

A z/OS JCL job (`jcl/MZNRUN.jcl`) drives the monthly cycle end-to-end:
DETERM → IFEE → IWATER → PWATER → REPORT → GLPOST.

### Status

Production at three CLO trustees as of 2026-Q1.  Indenture coverage is
complete for cash-flow CLOs (ramp / reinvestment / amortisation phases);
synthetic and middle-market CLOs are partially supported.

### License

Proprietary.  Internal use only.
