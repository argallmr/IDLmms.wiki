# AFG & DFG Magnetometers

`mms_fg_*` programs are for both AFG and DFG.

* [Calibrate & Orthogonalize](#calibrate-and-orthogonalize)
* [Despin and Rotate into GSE](#despin-and-rotate-into-gse)
* [Read Data Products](#read-data-products)


## Calibrate and Orthogonalize

Fluxgate L1A data is initially uncalibrated and in the spinning, non-orthogonal sensor 123 coordinate system. The strategy to process L1A into L1B data is to do the following:

1. Read L1A data with `mms_fg_read_l1a.pro`
2. Read hi- and lo-range calibration files with `mms_fg_read_cal.pro`
3. Calibrate L1A data with `mms_fg_calibrate.pro`
  * Separate hi- and lo-range data
  * Create a calibration matrix from cal parameters using `mms_fg_calparams2matrix.pro`
  * Apply calibration parameters to data using `mms_fg_calibrate_apply`
4. Rotate from OMB (orthogonalized 123 system) to SMPA with `mms_fg_xomb2smpa.pro`
5. Rotate from SMPA to BCS with `mms_fg_xbcs2smpa.pro`

All of this is wrapped up in the function `mms_fg_bcs.pro`. Here is an example.

```
;Data and calibration file names
dfg_file   = 'mms2_dfg_f128_l1a_20150318_v0.7.0.cdf'
hiCal_file = 'mms2_dfg_hirangecal_l2pre_20100101_v0.3.0.cdf'
loCal_file = 'mms2_dfg_lorangecal_l2pre_20100101_v0.3.0.cdf'

;Select time interval
tstart = '2015-03-18T00:00:00Z'
tend   = '2015-03-18T01:00:00Z'

;Calibrate the data
fg_bcs = mms_fg_bcs(dfg_file, hiCal_file, loCal_file, $
                    /CS_BCS, /CS_OMB, /CS_SENSOR, /CS_SMPA, $
                    TSTART=tstart, $
                    TEND=tend)

;See what is in the structure
IDL> help, fg_bcs
** Structure <183fc08>, 9 tags, length=885756672, data length=885756670, refs=1:
   EPOCH           LONG64    Array[1, 11057920]
   EPOCH_STAT      LONG64    Array[1, 86390]
   B_123           FLOAT     Array[3, 11057920]
   RANGE           BYTE      Array[1, 86390]
   SAMPLE_RATE     FLOAT     Array[1, 86390]
   ZMPA            FLOAT     Array[3, 11057920]
   B_BCS           FLOAT     Array[3, 11057920]
   B_OMB           FLOAT     Array[3, 11057920]
   B_SMPA          DOUBLE    Array[3, 11057920]
```

## Despin and Rotate into GSE

To reach QL, L2PRE or L2 levels, we need to despin and rotate into GSE. The basic process is:

1. Obtain data in SMPA with `mms_fg_bcs.pro`
2. Read sunpulse data with `mms_dss_read_sunpulse.pro`
3. Transform from SMPA to DMPA by despinning with `mms_dss_xdespin.pro`
  * Get spin phase with `mms_dss_sunpulse2phase.pro`
4. Read attitude data with `mms_fdoa_read_defatt.pro`
5. Transform to GSI with `mms_fdoa_xgei2despun.pro`
6. Rotate to GSE with `cxform.pro`

All of this is wrapped up in the function `mms_fg_gse.pro`. Here is an example:

```
;Data and calibration file names
dss_file   = 'mms1_fields_hk_l1b_101_20150318_v0.0.0.cdf'
dfg_file   = 'mms2_dfg_f128_l1a_20150318_v0.7.0.cdf'
hiCal_file = 'mms2_dfg_hirangecal_l2pre_20100101_v0.3.0.cdf'
loCal_file = 'mms2_dfg_lorangecal_l2pre_20100101_v0.3.0.cdf'

;Select time interval
tstart = '2015-03-18T00:00:00Z'
tend   = '2015-03-18T01:00:00Z'

;Read sunpulse data
dss = mms_dss_read_sunpulse(dss_file, /UNIQ_PULSE)

;Calibrate the data
fg_gse = mms_fg_gse(dfg_file, hiCal_file, loCal_file, /CS_DMPA, $
                    SUNPULSE=dss, $
                    TSTART=tstart, $
                    TEND=tend)

;See what is in the structure
IDL> help, fg_gse
** Structure <309d008>, 6 tags, length=14790832, data length=14790832, refs=1:
   EPOCH           LONG64    Array[1, 460751]
   EPOCH_STAT      LONG64    Array[1, 3600]
   RANGE           BYTE      Array[1, 3600]
   SAMPLE_RATE     FLOAT     Array[1, 3600]
   ZMPA            FLOAT     Array[3, 460751]
   B_DMPA          FLOAT     Array[3, 460751]
```

## Read Data Products

Official L1A, L1B, QL, and calibration data files can be read using the `mms_fg_read_*` programs.

```
;File names
dfg_l1a    = 'mms2_dfg_f128_l1a_20150318_v0.7.0.cdf'
dfg_l1b    = 'mms2_dfg_srvy_l1b_20150317_v0.0.3.cdf'
dfg_ql     = 'mms3_dfg_srvy_ql_20150418_v0.0.1.cdf'
hiCal_file = 'mms2_dfg_hirangecal_l2pre_20100101_v0.3.0.cdf'
loCal_file = 'mms2_dfg_lorangecal_l2pre_20100101_v0.3.0.cdf'

;Read the files
fg_l1a = mms_fg_read_l1a(dfg_l1a)
fg_l1b = mms_fg_read_l1b(dfg_l1b)
fg_ql  = mms_fg_read_ql(dfg_ql)
hiCal  = mms_fg_read_cal(loCal_file)
loCal  = mms_fg_read_cal(loCal_file)
```

Each program returns a data structure with the following contents:

```
IDL> help, fg_l1a
** Structure <170f508>, 5 tags, length=222281472, data length=222281470, refs=1:
   EPOCH           LONG64    Array[1, 11057920]
   EPOCH_STAT      LONG64    Array[1, 86390]
   B_123           FLOAT     Array[3, 11057920]
   RANGE           BYTE      Array[1, 86390]
   SAMPLE_RATE     FLOAT     Array[1, 86390]

IDL> help, fg_l1b
** Structure <170d088>, 3 tags, length=55295360, data length=55295360, refs=1:
   EPOCH           LONG64    Array[1, 1382384]
   B_BCS           FLOAT     Array[4, 1382384]
   B_OMB           FLOAT     Array[4, 1382384]

IDL> help, fg_ql
** Structure <22306e8>, 5 tags, length=55291840, data length=55291840, refs=1:
   EPOCH           LONG64    Array[1, 1382192]
   B_DMPA          FLOAT     Array[4, 1382192]
   B_GSM_DMPA      FLOAT     Array[4, 1382192]
   POS_GSE         FLOAT     Array[4, 130]
   POS_GSM         FLOAT     Array[4, 130]

IDL> help, hiCal
** Structure <30de208>, 7 tags, length=272, data length=272, refs=1:
   EPOCH           LONG64    Array[1, 4]
   GAIN            FLOAT     Array[3, 4]
   DTHETA          FLOAT     Array[2, 4]
   DPHI            FLOAT     Array[2, 4]
   U3              FLOAT     Array[2, 4]
   OFFSET          FLOAT     Array[3, 4]
   MPA             FLOAT     Array[3, 4]

IDL> help, loCal
** Structure <328b208>, 7 tags, length=272, data length=272, refs=1:
   EPOCH           LONG64    Array[1, 4]
   GAIN            FLOAT     Array[3, 4]
   DTHETA          FLOAT     Array[2, 4]
   DPHI            FLOAT     Array[2, 4]
   U3              FLOAT     Array[2, 4]
   OFFSET          FLOAT     Array[3, 4]
   MPA             FLOAT     Array[3, 4]
