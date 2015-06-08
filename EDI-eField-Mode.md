# EDI E-field mode

`mms_edi_*` programs handle electric field mode data from the Electron Drift Instrument.

* [Rotate to BCS](#rotate-into-bcs)
* [Despin and Rotate into GSE](#despin-and-rotate-into-gse)
* [Read Data Products](#read-data-products)

## Rotate into BCS

EDI L1A E-field data is initially in the spinning EDI sensor coordinate system. The strategy to process L1A data and get into the spacecraft body system is to:

1. Read L1A data with `mms_edi_read_efieldmode.pro`
2. Rotate data into BCS using `mms_instr_xxyz2ocs.pro`
3. Calculate the gun positions on the virtual spacecraft using `mms_intr_origins_ocs.pro`

Step 3 is required in order to calculate the electric field using `Bestarg`. All of these steps are wrapped-up in the function `mms_edi_bcs.pro`. Here is an example.

```
;Data and calibration file names
edi_file   = 'mms4_edi_slow_l1a_efield_20150422_v0.1.0.cdf'

;Select time interval
tstart = '2015-04-22T16:00:00Z'
tend   = '2015-04-22T17:00:00Z'

;Calibrate the data
edi_bcs = mms_edi_bcs(edi_file, /CS_EDI, /CS_BCS, $
                      TSTART = tstart, $
                      TEND   = tend)

;See what is in the structure
IDL> help, edi_bcs
** Structure <185ba08>, 36 tags, length=4496408, data length=4496396, refs=1:
   COUNT_GD12      LONG             28799
   EPOCH_GD12      LONG64    Array[1, 28799]
   AZIMUTH_GD12    FLOAT     Array[1, 28799]
   POLAR_GD12      FLOAT     Array[1, 28799]
   FV_GD12_123     FLOAT     Array[3, 28799]
   TOF_GD12        ULONG     Array[1, 28799]
   QUALITY_GD12    BYTE      Array[1, 28799]
   ENERGY_GD12     UINT      Array[1, 900]
   CHIP_WIDTH_GD12 DOUBLE    Array[1, 28799]
   CODE_LENGTH_GD12
                   DOUBLE    Array[1, 28799]
   NUM_CHIPS_GD12  UINT      Array[1, 28799]
   M_GD12          BYTE      Array[1, 28799]
   N_GD12          BYTE      Array[1, 28799]
   MAX_ADDR_GD12   BYTE      Array[1, 28799]
   COUNT_GD21      LONG             28799
   EPOCH_GD21      LONG64    Array[1, 28799]
   AZIMUTH_GD21    FLOAT     Array[1, 28799]
   POLAR_GD21      FLOAT     Array[1, 28799]
   FV_GD21_123     FLOAT     Array[3, 28799]
   TOF_GD21        ULONG     Array[1, 28799]
   QUALITY_GD21    BYTE      Array[1, 28799]
   ENERGY_GD21     UINT      Array[1, 900]
   CHIP_WIDTH_GD21 DOUBLE    Array[1, 28799]
   CODE_LENGTH_GD21
                   DOUBLE    Array[1, 28799]
   NUM_CHIPS_GD21  UINT      Array[1, 28799]
   M_GD21          BYTE      Array[1, 28799]
   N_GD21          BYTE      Array[1, 28799]
   MAX_ADDR_GD21   BYTE      Array[1, 28799]
   GUN_GD12_BCS    DOUBLE    Array[3]
   DET_GD12_BCS    DOUBLE    Array[3]
   GUN_GD21_BCS    DOUBLE    Array[3]
   DET_GD21_BCS    DOUBLE    Array[3]
   VIRTUAL_GUN1_BCS
                   DOUBLE    Array[3]
   VIRTUAL_GUN2_BCS
                   DOUBLE    Array[3]
   FV_GD12_BCS     DOUBLE    Array[3, 28799]
   FV_GD21_BCS     DOUBLE    Array[3, 28799]
```

## Despin and Rotate into GSE

Next, we need to despin and rotate into GSE. The basic process is:

1. Get EDI data in BCS coordinates with `mms_edi_bcs.pro`
2. Read attitude data with `mms_fdoa_read_defatt.pro`
3. Rotate data into SMPA with `mms_fdoa_xbcs2smpa.pro`
4. Read sunpulse data with `mms_dss_read_sunpulse.pro`
5. Transform from SMPA to DMPA by despinning with `mms_dss_xdespin.pro`
  * Get spin phase with `mms_dss_sunpulse2phase.pro`
6. Transform to GSI with `mms_fdoa_xgei2despun.pro`
7. Rotate to GSE with `cxform.pro`

All of this is wrapped-up in the function `mms_edi_gse.pro`. Here is an example:

```
;EDI and Sunpulse file names
dss_file = 'mms4_fields_hk_l1b_101_20150422_v0.3.1.cdf'
edi_file = 'mms4_edi_slow_l1a_efield_20150422_v0.1.0.cdf'

;Select time interval
tstart = '2015-04-22T16:00:00Z'
tend   = '2015-04-22T17:00:00Z'

;Read sunpulse data
dss = mms_dss_read_sunpulse(dss_file)

;Calibrate the data (rotation to GSE does not work yet)
edi_gse = mms_edi_gse(edi_file, /CS_DMPA, CS_GSE=0, $
                      SUNPULSE = dss, $
                      TSTART = tstart, $
                      TEND   = tend)

;See what is in the structure
IDL> help, edi_gse
** Structure <185fe08>, 34 tags, length=5187448, data length=5187428, refs=1:
   COUNT_GD12      LONG             28799
   EPOCH_GD12      LONG64    Array[1, 28799]
   AZIMUTH_GD12    FLOAT     Array[1, 28799]
   POLAR_GD12      FLOAT     Array[1, 28799]
   TOF_GD12        ULONG     Array[1, 28799]
   QUALITY_GD12    BYTE      Array[1, 28799]
   ENERGY_GD12     UINT      Array[1, 900]
   CHIP_WIDTH_GD12 DOUBLE    Array[1, 28799]
   CODE_LENGTH_GD12
                   DOUBLE    Array[1, 28799]
   NUM_CHIPS_GD12  UINT      Array[1, 28799]
   M_GD12          BYTE      Array[1, 28799]
   N_GD12          BYTE      Array[1, 28799]
   MAX_ADDR_GD12   BYTE      Array[1, 28799]
   COUNT_GD21      LONG             28799
   EPOCH_GD21      LONG64    Array[1, 28799]
   AZIMUTH_GD21    FLOAT     Array[1, 28799]
   POLAR_GD21      FLOAT     Array[1, 28799]
   TOF_GD21        ULONG     Array[1, 28799]
   QUALITY_GD21    BYTE      Array[1, 28799]
   ENERGY_GD21     UINT      Array[1, 900]
   CHIP_WIDTH_GD21 DOUBLE    Array[1, 28799]
   CODE_LENGTH_GD21
                   DOUBLE    Array[1, 28799]
   NUM_CHIPS_GD21  UINT      Array[1, 28799]
   M_GD21          BYTE      Array[1, 28799]
   N_GD21          BYTE      Array[1, 28799]
   MAX_ADDR_GD21   BYTE      Array[1, 28799]
   FV_GD12_DMPA    FLOAT     Array[3, 28799]
   GUN_GD12_DMPA   FLOAT     Array[3, 28799]
   DET_GD12_DMPA   FLOAT     Array[3, 28799]
   VIRTUAL_GUN1_DMPA
                   FLOAT     Array[3, 28799]
   FV_GD21_DMPA    FLOAT     Array[3, 28799]
   GUN_GD21_DMPA   FLOAT     Array[3, 28799]
   DET_GD21_DMPA   FLOAT     Array[3, 28799]
   VIRTUAL_GUN2_DMPA
                   FLOAT     Array[3, 28799]
```

## Read Data Products

Official L1A ambient and electric-field mode data can be read using the `mms_edi_read_*` programs.

```
;File names
edi_l1a_amb    = 'mms2_dfg_f128_l1a_20150318_v0.7.0.cdf'
edi_l1a_efield = 'mms2_dfg_srvy_l1b_20150317_v0.0.3.cdf'

;Read the files
edi_efield  = mms_edi_read_l1a_efield(edi_l1a_efield)
edi_ambient = mms_edi_read_l1a_amb(edi_l1a_amb)
```

Each program returns a data structure with the following contents:

```
IDL> help, edi
** Structure <38aa008>, 28 tags, length=7895744, data length=7895728, refs=1:
   COUNT_GD12      LONG             73024
   EPOCH_GD12      LONG64    Array[1, 73024]
   AZIMUTH_GD12    FLOAT     Array[1, 73024]
   POLAR_GD12      FLOAT     Array[1, 73024]
   FV_GD12_123     FLOAT     Array[3, 73024]
   TOF_GD12        ULONG     Array[1, 73024]
   QUALITY_GD12    BYTE      Array[1, 73024]
   ENERGY_GD12     UINT      Array[1, 2282]
   CHIP_WIDTH_GD12 DOUBLE    Array[1, 73024]
   CODE_LENGTH_GD12
                   DOUBLE    Array[1, 73024]
   NUM_CHIPS_GD12  UINT      Array[1, 73024]
   M_GD12          BYTE      Array[1, 73024]
   N_GD12          BYTE      Array[1, 73024]
   MAX_ADDR_GD12   BYTE      Array[1, 73024]
   COUNT_GD21      LONG             73024
   EPOCH_GD21      LONG64    Array[1, 73024]
   AZIMUTH_GD21    FLOAT     Array[1, 73024]
   POLAR_GD21      FLOAT     Array[1, 73024]
   FV_GD21_123     FLOAT     Array[3, 73024]
   TOF_GD21        ULONG     Array[1, 73024]
   QUALITY_GD21    BYTE      Array[1, 73024]
   ENERGY_GD21     UINT      Array[1, 2282]
   CHIP_WIDTH_GD21 DOUBLE    Array[1, 73024]
   CODE_LENGTH_GD21
                   DOUBLE    Array[1, 73024]
   NUM_CHIPS_GD21  UINT      Array[1, 73024]
   M_GD21          BYTE      Array[1, 73024]
   N_GD21          BYTE      Array[1, 73024]
   MAX_ADDR_GD21   BYTE      Array[1, 73024]
```