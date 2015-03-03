There about 10 combinations for 50+y EHTW T63 runs, including ECHAM only, ECHAM/SIT, ECHAM/SIT/TIMCOM, ECHAM/SIT/TIMCOM + q flux adjustment. Please check the following link from my dropbox. Then, you can find some preliminary analysis.

**1. cl run: (ECHAM/prescribed climate SST)**

    cl.T63L31.10.24.1000010100:
    Resolution: T63
    Time: 1000-1049
    ALPS Path： ${ALPS_PATH}/T63/cl.T63L31.10.24.1000010100
    You can find current status at 
    https://www.dropbox.com/sh/bj66w0ig2ruy43f/AAA-EGz_d2gDldREORoBY3JEa

***

**2. cs run: (ECHAM/SIT)**

    cl.T63L31.10.24.1000010100: 
    AGCM+one-column ocean model+ nudging >10m depth OCN Temperature (OT) 
    with 1 mo time scale, nudging >100m OT with 1d time scale, no sea 
    ice nudging).
    Resolution: T63
    Time: 1000-1049
    ALPS Path： ${ALPS_PATH}/T63/csnn1m1dF.T63.10.24.1000010100
    You can find preliminary analysis at 
    https://www.dropbox.com/sh/1h87hysgbidkxfa/AAAg55dyOqwLVek5Jqwm_MEGa

***

**3. cobinn run:**

    Cold start with No-Nudging default run.
    Resolution: T63
    Time: 1000-1049
    ALPS Path： ${ALPS_PATH}/T63/cobinn.T63O1.9.8.100001011y
    CLOUD Path： ${CLOUD_PATH}/T63/cobinn.T63O1.9.8.100001011y
    分析平台 Path： ${CLOUDA_PATH}/T63/cobinn.T63O1.9.8.100001011y
    網頁版雲端資料的分享平台： 
    http://140.110.142.5/owncloud/index.php/apps/filesdir=/exp/T63/
    cobinn.T63O1.9.8.100001011y
       
***

**4. cw5ob run:**
       
    cw5ob.T63O1.9.91.1200010100: (340-y runs completed)
    Warming start with default run.
    Resolution: T63
    Time: 1200-1540
    ALPS Path： ${ALPS_PATH}/T63/cw5ob.T63O1.9.91.1200010100
    CLOUD Path： ${CLOUD_PATH}/T63/cw5ob.T63O1.9.91.1200010100
    分析平台 Path： ${CLOUDA_PATH}/T63/cw5ob.T63O1.9.91.1200010100
    網頁版雲端資料的分享平台：
    http://140.110.142.5/owncloud/index.php/apps/filesdir=/exp/T63/
    cw5ob.T63O1.9.91.1200010100
    You can find current at 
    https://www.dropbox.com/sh/2boigc3hlnyf4iy/lgUdcU5R6F
         
***

**5. cob run:**

    cob.T63O1Z60.10.16.1000010100: 
    (ocn with 60 levels)(300-y runs completed)
    Cold start with default run.
    Resolution: T63
    Time: 1000-1300
    ALPS Path： ${ALPS_PATH}/T63/cob.T63O1Z60.10.16.1000010100
    CLOUD Path： ${CLOUD_PATH}/T63/cob.T63O1Z60.10.16.1000010100
    分析平台 Path： ${CLOUDA_PATH}/T63/cob.T63O1Z60.10.16.1000010100
    網頁版雲端資料的分享平台： 
    http://140.110.142.5/owncloud/index.php/apps/filesdir=/exp/T63/
    cob.T63O1Z60.10.16.1000010100
    You can see preliminary analysis at: 
    https://www.dropbox.com/sh/yazf05kfh06ms5d/JTR64EZTfK

***

**6. cobST run:**

    cobCT.T63O1.10.221.1000010100: 
    Open all the straits by using porous medium parameterization. 
    Much shorter timestep is needed. 
    You can find current status at 
    https://www.dropbox.com/sh/v2lauk1j5o4h5og/ZgsW6Ax0yg

***

**7. cob run:**

    cob.T63O1Z60.10.226.1000010100: 
    (ocn with 60 levels) (60-y runs completed)
    Resolution: T63
    Time: 1000-1060
    OCN dynamically coupled with one column ocean (SIT) at each ATM time step.
    Cold start with default run. 
    ALPS Path： ${ALPS_PATH}/T63/cob.T63O1Z60.10.226.1000010100
    You can see preliminary analysis at:
    https://www.dropbox.com/sh/xy1xx275tnh9cnu/AAAu3PrezaQmRwhod2GG_a_Za

***

**8. cod run:**
       
    cod.T63O1Z60.10.238.1000010100: 
    (ocn with 60 levels) (100-y runs completed)
    Resolution: T63
    Time: 1000-1099
    OCN dynamically coupled with one column ocean (SIT) at daily interval.
    Cold start with default run. 
    ALPS Path： ${ALPS_PATH}/T63/cod.T63O1Z60.10.238.1000010100
    You can see preliminary analysis at: 
    https://www.dropbox.com/sh/pbqc1uo5dub7gih/AACG8PNvMKWZLsywDPtVR127a

***

**9. cod1m1m1mF run:**

    cod1m1m1mF.T63O1Z60.10.24.1000010100: 
    (ocn with 60 levels) (50-y runs completed)
    AGCM+3-d ocean model with 1m (0-10m depth) 1m (10-100m depth) 
    1m (>100m depth) Nudging (ECHAM/SIT/TIMCOM)
    Using WOA ocean profile data for nudging.
    Resolution: T63
    Time: 1000-1049
    Cold start with default run. 
    ALPS Path： ${ALPS_PATH}/T63/cod1m1m1mF.T63O1Z60.10.24.1000010100
    You can see preliminary analysis at: 
    https://www.dropbox.com/sh/jy90wk1qn42ayat/AAA4KsIwS75wau-Kdt4rvBjVa

***

**10. codq run:**

    codq.T63O1Z60.10.24.1000010100: 
    (ocn with 60 levels) (100-y runs completed)
    AGCM+3-d ocean model with q-flux adjustment (ECHAM/SIT/TIMCOM)
    Using WOA ocean profile data for nudging.
    Resolution: T63
    Time: 1000-1068
    Cold start with qflux adjustment run. 
    The q-flux is derived from the above "cod1m1m1mF" run using 1040-1049 data. 
    ALPS Path： ${ALPS_PATH}/T63/codq.T63O1Z60.10.24.1000010100
    You can see preliminary analysis at: 
    https://www.dropbox.com/sh/4mo7ffdx52l8wl8/AAD2eHAZgkK4afskCWLMlPkla
    
***

**11. cod.T63O1Z60.10.334.1000010100 run:**

    cod.T63O1Z60.10.334.1000010100: 
    (ocn with 60 levels) (14-y runs completed)
    AGCM+3-d ocean model with high-current killer (ECHAM/SIT/TIMCOM)
    damp_high_vel(i,j,ih)=
      DAMP_high_current*(ABS(W(i,j,KB(i,j,ih),ih))/2.E5_dp
      +MERGE(1._dp,0._dp,lhigh_current(i,j,ih))) 
    and damp_high_vel for all the depths
    Resolution: T63
    Time: 1000-1014
    Cold start with high-current killer run. 
    ALPS Path： ${ALPS_PATH}/T63/cod.T63O1Z60.10.334.1000010100
    You can see preliminary analysis at: 
    https://www.dropbox.com/sh/kli6ypbbze01c7l/AAADUsy7wqlfR1KGXEOi3E3Oa
    https://www.dropbox.com/s/0beapkh6lzfpesd/
    cod.T63O1Z60.10.334.sitwt-obswt.tend.Global.jpg
  