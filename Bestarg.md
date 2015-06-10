# Bestarg

The Best Target, or "Bestarg", approach to finding the drift-step vector, was originally implemented for Cluster EDI, and can be found in `edi_piso_v0.zip`. It is being adapted for use with MMS EDI under the `bestarg` directory of this `MMS` repository. This wiki intends to be an overview of Bestarg for MMS.

* [History](#history)
* [Test Case](#test-case)
* [MMS, EDI & Bestarg](#mms-edi-bestarg)
  * [Preprocessing](#preprocessing)
    * [Data Flow](#preprocessing-flow)
  * [Bestarg](#bestarg)
    * [Data Flow](#bestarg-flow)

## History

Bestarg is a program that attempts to determine the distance and direction that an electron travels via the ExB drift in one gyro-motion. This distance is known as the "drift step". Two methods of calculating it are the Triangulation and the Time-of-Flight methods.

Preprocessing of Cluster data caused Bestarg to get wrapped up inside of what is called EDI PISO. EDI PISO was intended to automate Bestarg -- taking raw EDI data, calculating the drift step, drift velocity, and electric field, and rotating it into various coordinate systems.

For MMS, much of the preprocessing has already been taken care of in the form of beam files -- EDI's level 1A data product. As a result, most of EDI PISO is no longer required. Our goal is to extract Bestarg from EDI PISO and make it work with MMS data.

## Test Case

As a first step, we simply extracted `bestarg.pro` and all of its dependencies. This:

1. EDI PISO
2. Bestarg
3. More EDI PISO

became 

1. Bestarg

We stopped EDI PISO just after it entered `bestarg.pro` and created a `.sav` file with all of the required input and common block data. We then threw away everything involved in steps 1 and 3 to see what happens.

This is done in `MMS/Bestarg/bestarg_mms_local.pro`. From here, we our goals are to

* Process level 1A beam files
* Pipe processed EDI data into Bestarg
* Figure out what the input and common block variables are and which are necessary
* Continue debugging

## MMS, EDI & Bestarg

### Preprocessing

[1]: https://github.com/argallmr/MMS/wiki/EDI-eField-Mode
[2]: 

Preprocessing of EDI data involves taking the firing vectors from EDI level 1A data, as well as the GDU positions, transforming them from EDI to SMPA coordinates, despinning into DMPA, then rotating into GSE.

1. Read L1A file with `mms_edi_read_l1a_efield`
  * Compute firing vectors
2. Obtain gun and detector positions from `mms_instr_origins_ocs`
  * Compute gun positions on virtual spacecraft
3. Rotate from EDI to BCS with `mms_instr_xxyz2ocs`
4. Rotate from BCS to SMPA with `mms_fdoa_xdespin`
  * Read FDOA definitive attitude data with `mms_fdoa_read_defatt`
5. Despin with `mms_dss_xdespin`
  * Read DSS sunpulse files with `mms_dss_read_sunpulse`
6. Rotate into GSE with `cxform`

Steps 1-3 can be achieved with [`mms_edi_bcs`][1] and steps 1-6 with [`mms_edi_gse`][1].

---

From here, we need to prepare the data to be input into Bestarg. The official electric field data product produced by EDI is on a 5-second cadence, and to calculate it, we must project beams into the plane perpendicular to the magnetic field. 

1. Calculate beam width with `mms_edi_beam_width`
2. Compute the average magnetic field with `mms_edi_bavg`
3. Map quantities to Bestarg input parameters
4. Calculate |B| and the gyro-period, gyro-radius, and velocity of the fired electrons.
5. Call Bestarg

This is all done in `mms_edi_bestarg`, which takes file names as inputs. `mms_sdc_bestarg` is a wrapper that finds input files from the SDC directory structure and passes them to `mms_edi_bestarg`

#### Preprocessing Flow
* `mms_sdc_bestarg`
  * `mms_edi_bestarg`
    * `mms_fg_read_ql`
    * `mms_edi_gse`
    * `mms_edi_beam_width`
    * `mms_edi_bavg`
    * `bestarg`

### Bestarg

Bestarg starts with a giant parameter list, followed by a common block containing over a hundred global variables. We have still not been able to penetrate this barrier. After the common block, the top-level data flow is described below.

#### Bestarg Flow

* `bestarg`
  * `ep_prep_order`
  * `ep_method_logic_rmt_sa`
  * `ep_choose_tri_beams`
  * `ep_bestarg_grids`
  * `ep_calc_chisurf`
  * `ep_assign_order`
  * `ep_outlier_removal`
  * `ep_choose_tri_beams`
  * `ep_calc_chisurf`
  * `ep_define_worthiness`
  * `ep_method_logic[*]`
  * `ep_param_errors`