## This is an example of how to do pre-industrial runs on the Oslo CTM3. Keep in mind that in this case, the stratosphere must be turned off and pre-industrial times are taken as 1850. 

In order to do pre-industrial runs in a simple way, two things must be done: 
1. Scale down the methane-field
2. add a proper tracer list with the wanted year (in this case, 1850)

**Recipe:**

1. How to scale down the methane field in _ch4routines.f90_:

* Make sure _CH4TYPE = 1_

* In the subroutine _update_ch4surface_, both _ch4surface_hymn_ and _ch4surface_scale_hymn_ must be called

* In the subroutine _ch4surface_scale_hymn_, the year for pre-industrial runs (in this example, both 1750 and 1850 is added) must be added: 


`    !// Local parameters` 

    `integer, parameter :: nObs = 35` 

    `real(r8), dimension(nObs), parameter :: ANNUAL_CH4 = &`

      `(/ 722.00_r8, 808.25_r8, 1644.56_r8, 1657.39_r8, 1669.79_r8, 1682.08_r8, 1693.18_r8, &`

         `1704.10_r8, 1714.00_r8, 1724.64_r8, 1735.35_r8, 1736.38_r8, &`

         `1741.84_r8, 1748.73_r8, 1751.02_r8, 1754.36_r8, 1765.34_r8, &`

         `1772.00_r8, 1773.00_r8, 1771.04_r8, 1772.59_r8, 1776.92_r8, &`

         `1776.94_r8, 1773.96_r8, 1774.69_r8, 1781.14_r8, 1786.77_r8, &`

         `1793.21_r8, 1798.65_r8, 1803.01_r8, 1808.23_r8, 1813.32_r8, &`

         `1822.49_r8, 1833.99_r8, 1842.99_r8 /)`

    `integer, dimension(nObs), parameter :: ANNUAL_YEAR = &`

      `(/ 1750, 1850, 1984, 1985, 1986, 1987, 1988, 1989, 1990, 1991, 1992, 1993, &`

          `1994, 1995, 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003, &`

          `2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013, &`

          `2014, 2015, 2016 /)`

The scaling in this example is hardcoded to make sure its scaled by the year 1850: 

` SCALE = ANNUAL_CH4(2)/ANNUAL_CH4(YCH4) ! ANNUAL_CH4(2) = 1850 value`

    `CH4FIELD(:,:) = CH4FIELD(:,:) * SCALE`

* In the subroutine _set_ch4_stt_, the whole field (x, y and z) is scaled by the same value. Again, this is hardcoded in this example, and the field is scaled by scale = 808.25_r8/1776.92_r8, which are the 1850 and 2003 concentrations of methane, respectively. 

Set the scaling devisor (meansfc) to the 2003 value to activate the scaling - comment the original value out: 

`!real(r8), parameter :: meansfc = 0._r8 ! Skip scaling`

And add the line:

`real(r8), parameter :: meansfc = 1776.92_r8 ! 2003 value`
    
Then change hymnmean into the 1850 value:

    `if (meansfc .gt. 0._r8) then`

    `STT(:,:,:,trsp_idx(46)) = STT(:,:,:,trsp_idx(46))*808.25_r8/meansfc`

    `write(6,'(a,2es16.4)') '* Scaling 3D CH4 (ppbv) from/to:', &`

            `hymnmean, meansfc`

* The subroutine _set_ch4_stt_ must be called (uncommented) in the module _pmain.f90_

2. The tracer list used in this example is _Ltracer_emis_ceds17_1850_megan.d_ which is similar to the other ceds-tracer lists, you just need to change the years to 1850 (in this case). The gfed tracer lists does not work well with this setup. 
