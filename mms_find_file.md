# Find MMS Files

[1]: https://github.com/argallmr/MrIDLlib/wiki/MrFile_Search
[2]: https://github.com/argallmr/MrIDLlib/wiki/MrTokens

The program `mms_find_files` is a wrapper for [MrFile_Search][1] designed specifically to locate MMS files within either a unique directory structure or a structure that models that of the Science Data Center.

* [SDC Structure](#sdc-directory-structure)
* [Local Structure](#local-directory-structure)

## SDC Directory Structure

The SDC directory structure is modeled after the MMS file naming convention. Namely, a file formatted as

```
observatory_instrument_mode_level_optdesc_tstart_version.cdf
```

will be in the directory

```
[sdc root]/observatory/instrument/mode/level/optdesc/year/month/
```

If you provide the parts of the file name, `mms_file_search` will build the correct directory structure and file name, then go out and find the for you. As an example, let's look for an MMS1 EDP commissioning-mode quick-look file from April, 2015.

```
files = mms_find_file( 'mms1', 'edp', 'comm', 'ql', $
                       OPTDESC   = 'dce2d', $
                       SDC_ROOT  = '/nfs/mmsa/sdc/', $
                       TSTART    = '2015-04-27T00:00:00Z', $
                       TEND      = '2015-04-27T24:00:00Z', $
                       TIMEORDER = '%Y%M%d%H%m%S' )

IDL> print, files
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427000000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427060000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427120000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427180000_v0.0.0.cdf
```

The search was performed on the Chipolata server, where a mirror of the official SDC is mounted to `'/nfs/mmsa/sdc/'`. Also, because the EDP files are so large, they are broken into 6-hour increments. This is atypical of the majority of MMS data files, which are full-day files. As a result, in addition to the year, month, and day, EDP includes hour, minute, and seconds in its file name. To accomodate this, we need to change `TIMEORDER` to also include hour (`'%H'), minute (`'%m'), and second (`'%S').

## Local Directory Structure

If data files are stored locally under a different directory structure, you can use the `DIRECTORY` keyword instead of the `SDC_ROOT` keyword. Keep in mind that any token recognized by the [MrTokens][2] functions can replace time elements or include regular expressions.

Consider the directory structure

```
directory = '/home/user/Data/MMS/EDP/'
```

We can search for files within this like so

```
files = mms_find_file( 'mms1', 'edp', 'comm', 'ql', $
                       OPTDESC   = 'dce2d', $
                       DIRECTORY = directory, $
                       TSTART    = '2015-04-27T00:00:00Z', $
                       TEND      = '2015-04-27T24:00:00Z', $
                       TIMEORDER = '%Y%M%d%H%m%S' )

IDL> print, files
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427000000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427060000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427120000_v0.0.0.cdf
/nfs/mmsa/sdc/mms1/edp/comm/ql/dce2d/2015/04/mms1_edp_comm_ql_dce2d_20150427180000_v0.0.0.cdf
```