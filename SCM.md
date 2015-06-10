# SCM Magnetometer

`mms_sc_*` programs are for the searchcoil magnetometer.

* [Calibrate](#calibrate)
* [Despin and Rotate into GSE](#despin-and-rotate-into-gse)
* [Read Data Products](#read-data-products)

## Calibrate

Searchcoil L1A data is initially uncalibrated and in the spinning sensor 123 coordinate system. The strategy to process L1A into L1B data is to do the following:

1. Read L1A data with `mms_sc_read_l1a.pro`
2. Read calibration files with `mms_sc_read_caltab.pro`
3. Convert telemetry counts to nT using `mms_sc_number2nT.pro`
4. Calibrate L1A data with `mms_sc_calibrate.pro`
  * Fourier transform intervals of data
  * Interpolate the transfer function to the frequencies bins produced by FFT with `mms_sc_tf_compensate.pro`
  * Divide the data by this compensate array
  * Transform back into the time domain
4. Rotate from OMB (calibrated 123 system) to SMPA with `mms_fg_xomb2smpa.pro`
5. Rotate from SMPA to BCS with `mms_fg_xbcs2smpa.pro`

All of this is wrapped up in the function `mms_sc_bcs.pro`. Here is an example.

## Despin and Rotate into GSE

To reach QL, L2PRE or L2 levels, we need to despin and rotate into GSE. The basic process is:

1. Obtain data in SMPA with `mms_sc_bcs.pro`
2. Read sunpulse data with `mms_dss_read_sunpulse.pro`
3. Transform from SMPA to DMPA by despinning with `mms_dss_xdespin.pro`
  * Get spin phase with `mms_dss_sunpulse2phase.pro`
4. Read attitude data with `mms_fdoa_read_defatt.pro`
5. Transform to GSI with `mms_fdoa_xgei2despun.pro`
6. Rotate to GSE with `cxform.pro`

All of this is wrapped up in the function `mms_sc_gse.pro`. Here is an example:

## Read Data Products

Official L1A and calibration data files can be read using the `mms_fg_read_*` programs.

```
;File names
scm_l1a  = 'mms2_scm_comm_l1a_sc256_20150317_v0.8.0.cdf'
cal_file = 'mms2_scm2_caltab_20120305000000_v1.txt'

;Read the files
scm_l1a = mms_sc_read_l1a(scm_l1a)
cal     = mms_sc_read_cal(cal_file)
```

Each program returns a data structure with the following contents: