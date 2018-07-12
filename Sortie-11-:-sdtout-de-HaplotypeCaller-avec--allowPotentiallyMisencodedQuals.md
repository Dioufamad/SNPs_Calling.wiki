```
INFO  15:30:46,933 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  15:30:46,935 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 
INFO  15:30:46,935 HelpFormatter - Copyright (c) 2010 The Broad Institute 
INFO  15:30:46,935 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk 
INFO  15:30:46,938 HelpFormatter - Program Args: -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned_misencBQSallowed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_misencBQSallowed_raw_snp_indels.vcf -rf BadCigar -allowPotentiallyMisencodedQuals 
INFO  15:30:46,944 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  15:30:46,944 HelpFormatter - Date/Time: 2018/06/28 15:30:46 
INFO  15:30:46,944 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  15:30:46,944 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  15:30:46,999 GenomeAnalysisEngine - Strictness is SILENT 
INFO  15:30:47,067 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 250 
INFO  15:30:47,073 SAMDataSource$SAMReaders - Initializing SAMRecords in serial 
INFO  15:30:47,083 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.01 
INFO  15:30:47,089 HCMappingQualityFilter - Filtering out reads with MAPQ < 20 
INFO  15:30:47,150 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files 
INFO  15:30:47,254 GenomeAnalysisEngine - Done preparing for traversal 
INFO  15:30:47,254 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  15:30:47,255 ProgressMeter -                 |      processed |    time |         per 1M |           |   total | remaining 
INFO  15:30:47,255 ProgressMeter -        Location | active regions | elapsed | active regions | completed | runtime |   runtime 
INFO  15:30:47,255 HaplotypeCaller - Disabling physical phasing, which is supported only for reference-model confidence output 
INFO  15:30:47,319 HaplotypeCaller - Using global mismapping rate of 45 => -4.5 in log10 likelihood units 
Using AVX accelerated implementation of PairHMM
INFO  15:30:48,206 VectorLoglessPairHMM - libVectorLoglessPairHMM unpacked successfully from GATK jar file 
INFO  15:30:48,206 VectorLoglessPairHMM - Using vectorized implementation of PairHMM 
INFO  15:31:17,259 ProgressMeter -    Chr1:1236087              0.0    30.0 s           49.6 w        0.3%     2.5 h       2.5 h 
INFO  15:31:47,261 ProgressMeter -    Chr1:2316426              0.0    60.0 s           99.2 w        0.6%     2.7 h       2.7 h 
INFO  15:32:17,262 ProgressMeter -    Chr1:3690536              0.0    90.0 s          148.8 w        1.0%     2.5 h       2.5 h 
INFO  15:32:47,264 ProgressMeter -    Chr1:4815231              0.0   120.0 s          198.4 w        1.3%     2.6 h       2.6 h 
INFO  15:33:17,265 ProgressMeter -    Chr1:6235347              0.0     2.5 m          248.0 w        1.7%     2.5 h       2.5 h 
INFO  15:33:47,266 ProgressMeter -    Chr1:7530920              0.0     3.0 m          297.6 w        2.0%     2.5 h       2.4 h 
INFO  15:34:17,267 ProgressMeter -    Chr1:8961925              0.0     3.5 m          347.2 w        2.4%     2.4 h       2.4 h 
INFO  15:34:47,268 ProgressMeter -   Chr1:10291338              0.0     4.0 m          396.8 w        2.7%     2.4 h       2.4 h 
INFO  15:35:17,269 ProgressMeter -   Chr1:11458500              0.0     4.5 m          446.5 w        3.1%     2.5 h       2.4 h 
INFO  15:35:47,270 ProgressMeter -   Chr1:12588505              0.0     5.0 m          496.1 w        3.4%     2.5 h       2.4 h 
INFO  15:36:17,271 ProgressMeter -   Chr1:13902989              0.0     5.5 m          545.7 w        3.7%     2.5 h       2.4 h 
INFO  15:36:47,272 ProgressMeter -   Chr1:15286145              0.0     6.0 m          595.3 w        4.1%     2.5 h       2.4 h 
INFO  15:37:17,274 ProgressMeter -   Chr1:16396978              0.0     6.5 m          644.9 w        4.4%     2.5 h       2.4 h 
INFO  15:37:47,275 ProgressMeter -   Chr1:17536942              0.0     7.0 m          694.5 w        4.7%     2.5 h       2.4 h 
INFO  15:38:17,276 ProgressMeter -   Chr1:18691190              0.0     7.5 m          744.1 w        5.0%     2.5 h       2.4 h 
INFO  15:38:57,277 ProgressMeter -   Chr1:21259254              0.0     8.2 m          810.2 w        5.7%     2.4 h       2.3 h 
INFO  15:39:27,278 ProgressMeter -   Chr1:22505490              0.0     8.7 m          859.8 w        6.0%     2.4 h       2.3 h 
INFO  15:39:57,279 ProgressMeter -   Chr1:23638322              0.0     9.2 m          909.4 w        6.3%     2.4 h       2.3 h 
INFO  15:40:27,280 ProgressMeter -   Chr1:24712915              0.0     9.7 m          959.0 w        6.6%     2.4 h       2.3 h 
INFO  15:40:57,281 ProgressMeter -   Chr1:26152383              0.0    10.2 m         1008.6 w        7.0%     2.4 h       2.3 h 
INFO  15:41:27,283 ProgressMeter -   Chr1:27715497              0.0    10.7 m         1058.2 w        7.4%     2.4 h       2.2 h 
INFO  15:41:57,284 ProgressMeter -   Chr1:28896359              0.0    11.2 m         1107.9 w        7.7%     2.4 h       2.2 h 
INFO  15:42:27,285 ProgressMeter -   Chr1:30144754              0.0    11.7 m         1157.5 w        8.0%     2.4 h       2.2 h 
INFO  15:42:57,286 ProgressMeter -   Chr1:31199868              0.0    12.2 m         1207.1 w        8.3%     2.4 h       2.2 h 
INFO  15:43:27,288 ProgressMeter -   Chr1:32430153              0.0    12.7 m         1256.7 w        8.6%     2.4 h       2.2 h 
INFO  15:43:57,289 ProgressMeter -   Chr1:33779254              0.0    13.2 m         1306.3 w        9.0%     2.4 h       2.2 h 
INFO  15:44:27,290 ProgressMeter -   Chr1:35064772              0.0    13.7 m         1355.9 w        9.3%     2.4 h       2.2 h 
INFO  15:44:57,291 ProgressMeter -   Chr1:36405588              0.0    14.2 m         1405.5 w        9.7%     2.4 h       2.2 h 
INFO  15:45:27,292 ProgressMeter -   Chr1:37846256              0.0    14.7 m         1455.1 w       10.1%     2.4 h       2.2 h 
INFO  15:45:57,293 ProgressMeter -   Chr1:39036190              0.0    15.2 m         1504.7 w       10.4%     2.4 h       2.2 h 
INFO  15:46:27,295 ProgressMeter -   Chr1:40391838              0.0    15.7 m         1554.3 w       10.8%     2.4 h       2.2 h 
INFO  15:46:57,296 ProgressMeter -   Chr1:41818186              0.0    16.2 m         1603.9 w       11.1%     2.4 h       2.1 h 
INFO  15:47:27,297 ProgressMeter -     Chr2:289672      4.3270923E7    16.7 m           23.0 s       11.6%     2.4 h       2.1 h 
INFO  15:47:57,298 ProgressMeter -    Chr2:2119131      4.3270923E7    17.2 m           23.0 s       12.1%     2.4 h       2.1 h 
INFO  15:48:27,299 ProgressMeter -    Chr2:3401153      4.3270923E7    17.7 m           24.0 s       12.4%     2.4 h       2.1 h 
INFO  15:48:57,300 ProgressMeter -    Chr2:4910106      4.3270923E7    18.2 m           25.0 s       12.8%     2.4 h       2.1 h 
INFO  15:49:27,301 ProgressMeter -    Chr2:6242329      4.3270923E7    18.7 m           25.0 s       13.2%     2.4 h       2.0 h 
INFO  15:49:57,303 ProgressMeter -    Chr2:7222724      4.3270923E7    19.2 m           26.0 s       13.5%     2.4 h       2.1 h 
INFO  15:50:27,304 ProgressMeter -    Chr2:8340764      4.3270923E7    19.7 m           27.0 s       13.8%     2.4 h       2.1 h 
INFO  15:50:57,305 ProgressMeter -   Chr2:10043380      4.3270923E7    20.2 m           27.0 s       14.2%     2.4 h       2.0 h 
INFO  15:51:27,307 ProgressMeter -   Chr2:11128978      4.3270923E7    20.7 m           28.0 s       14.5%     2.4 h       2.0 h 
INFO  15:51:57,309 ProgressMeter -   Chr2:12377068      4.3270923E7    21.2 m           29.0 s       14.8%     2.4 h       2.0 h 
INFO  15:52:27,310 ProgressMeter -   Chr2:13323868      4.3270923E7    21.7 m           30.0 s       15.1%     2.4 h       2.0 h 
INFO  15:52:57,312 ProgressMeter -   Chr2:14339958      4.3270923E7    22.2 m           30.0 s       15.4%     2.4 h       2.0 h 
INFO  15:53:27,313 ProgressMeter -   Chr2:15314573      4.3270923E7    22.7 m           31.0 s       15.6%     2.4 h       2.0 h 
INFO  15:53:57,314 ProgressMeter -   Chr2:16420097      4.3270923E7    23.2 m           32.0 s       15.9%     2.4 h       2.0 h 
INFO  15:54:27,315 ProgressMeter -   Chr2:17441065      4.3270923E7    23.7 m           32.0 s       16.2%     2.4 h       2.0 h 
INFO  15:54:57,317 ProgressMeter -   Chr2:18888002      4.3270923E7    24.2 m           33.0 s       16.6%     2.4 h       2.0 h 
INFO  15:55:27,318 ProgressMeter -   Chr2:20375433      4.3270923E7    24.7 m           34.0 s       17.0%     2.4 h       2.0 h 
INFO  15:55:57,319 ProgressMeter -   Chr2:21771964      4.3270923E7    25.2 m           34.0 s       17.3%     2.4 h     120.0 m 
INFO  15:56:27,320 ProgressMeter -   Chr2:23057396      4.3270923E7    25.7 m           35.0 s       17.7%     2.4 h     119.5 m 
INFO  15:56:57,321 ProgressMeter -   Chr2:24375068      4.3270923E7    26.2 m           36.0 s       18.0%     2.4 h     118.9 m 
INFO  15:57:27,322 ProgressMeter -   Chr2:25655582      4.3270923E7    26.7 m           36.0 s       18.4%     2.4 h     118.5 m 
INFO  15:57:57,324 ProgressMeter -   Chr2:26963308      4.3270923E7    27.2 m           37.0 s       18.7%     2.4 h     117.9 m 
INFO  15:58:27,325 ProgressMeter -   Chr2:28426821      4.3270923E7    27.7 m           38.0 s       19.1%     2.4 h     117.1 m 
INFO  15:58:57,326 ProgressMeter -   Chr2:30104900      4.3270923E7    28.2 m           39.0 s       19.6%     2.4 h     115.8 m 
INFO  15:59:27,329 ProgressMeter -   Chr2:31407203      4.3270923E7    28.7 m           39.0 s       19.9%     2.4 h     115.3 m 
INFO  15:59:57,330 ProgressMeter -   Chr2:32814746      4.3270923E7    29.2 m           40.0 s       20.3%     2.4 h     114.6 m 
INFO  16:00:27,331 ProgressMeter -   Chr2:33945140      4.3270923E7    29.7 m           41.0 s       20.6%     2.4 h     114.4 m 
INFO  16:00:57,332 ProgressMeter -   Chr2:35189048      4.3270923E7    30.2 m           41.0 s       20.9%     2.4 h     114.1 m 
INFO  16:01:27,333 ProgressMeter -     Chr3:934536      7.9208173E7    30.7 m           23.0 s       21.4%     2.4 h     112.9 m 
INFO  16:01:57,334 ProgressMeter -    Chr3:2128420      7.9208173E7    31.2 m           23.0 s       21.7%     2.4 h     112.6 m 
INFO  16:02:27,336 ProgressMeter -    Chr3:3412246      7.9208173E7    31.7 m           23.0 s       22.0%     2.4 h     112.1 m 
INFO  16:02:57,337 ProgressMeter -    Chr3:4684597      7.9208173E7    32.2 m           24.0 s       22.4%     2.4 h     111.7 m 
INFO  16:03:37,338 ProgressMeter -    Chr3:6378742      7.9208173E7    32.8 m           24.0 s       22.8%     2.4 h     111.1 m 
INFO  16:04:07,339 ProgressMeter -    Chr3:7697782      7.9208173E7    33.3 m           25.0 s       23.2%     2.4 h     110.5 m 
INFO  16:04:37,340 ProgressMeter -    Chr3:9040323      7.9208173E7    33.8 m           25.0 s       23.5%     2.4 h     110.0 m 
INFO  16:05:07,341 ProgressMeter -   Chr3:10248526      7.9208173E7    34.3 m           26.0 s       23.8%     2.4 h     109.6 m 
INFO  16:05:37,342 ProgressMeter -   Chr3:11430943      7.9208173E7    34.8 m           26.0 s       24.2%     2.4 h     109.3 m 
INFO  16:06:07,343 ProgressMeter -   Chr3:12699458      7.9208173E7    35.3 m           26.0 s       24.5%     2.4 h     108.9 m 
INFO  16:06:37,347 ProgressMeter -   Chr3:13474437      7.9208173E7    35.8 m           27.0 s       24.7%     2.4 h     109.2 m 
INFO  16:07:07,348 ProgressMeter -   Chr3:14468952      7.9208173E7    36.3 m           27.0 s       25.0%     2.4 h     109.2 m 
INFO  16:07:37,349 ProgressMeter -   Chr3:15645573      7.9208173E7    36.8 m           27.0 s       25.3%     2.4 h     108.8 m 
INFO  16:08:07,350 ProgressMeter -   Chr3:16926776      7.9208173E7    37.3 m           28.0 s       25.6%     2.4 h     108.3 m 
INFO  16:08:37,353 ProgressMeter -   Chr3:18074680      7.9208173E7    37.8 m           28.0 s       25.9%     2.4 h     108.0 m 
INFO  16:09:07,354 ProgressMeter -   Chr3:19257578      7.9208173E7    38.3 m           29.0 s       26.3%     2.4 h     107.7 m 
INFO  16:09:37,355 ProgressMeter -   Chr3:20039329      7.9208173E7    38.8 m           29.0 s       26.5%     2.4 h     107.9 m 
INFO  16:10:07,358 ProgressMeter -   Chr3:20954980      7.9208173E7    39.3 m           29.0 s       26.7%     2.5 h     108.0 m 
INFO  16:10:37,359 ProgressMeter -   Chr3:22162476      7.9208173E7    39.8 m           30.0 s       27.0%     2.5 h     107.6 m 
INFO  16:11:07,360 ProgressMeter -   Chr3:23245872      7.9208173E7    40.3 m           30.0 s       27.3%     2.5 h     107.3 m 
INFO  16:11:37,361 ProgressMeter -   Chr3:24465421      7.9208173E7    40.8 m           30.0 s       27.6%     2.5 h     106.9 m 
INFO  16:12:07,362 ProgressMeter -   Chr3:25814625      7.9208173E7    41.3 m           31.0 s       28.0%     2.5 h     106.3 m 
INFO  16:12:37,364 ProgressMeter -   Chr3:27393746      7.9208173E7    41.8 m           31.0 s       28.4%     2.5 h     105.4 m 
INFO  16:13:07,365 ProgressMeter -   Chr3:28648698      7.9208173E7    42.3 m           32.0 s       28.8%     2.5 h     104.9 m 
INFO  16:13:37,366 ProgressMeter -   Chr3:29866569      7.9208173E7    42.8 m           32.0 s       29.1%     2.5 h     104.5 m 
INFO  16:14:07,367 ProgressMeter -   Chr3:31283552      7.9208173E7    43.3 m           32.0 s       29.5%     2.5 h     103.8 m 
INFO  16:14:47,368 ProgressMeter -   Chr3:33078810      7.9208173E7    44.0 m           33.0 s       29.9%     2.4 h     103.0 m 
INFO  16:15:17,369 ProgressMeter -   Chr3:34468546      7.9208173E7    44.5 m           33.0 s       30.3%     2.4 h     102.3 m 
INFO  16:15:47,370 ProgressMeter -   Chr3:35725618      7.9208173E7    45.0 m           34.0 s       30.6%     2.4 h     101.9 m 
INFO  16:16:17,371 ProgressMeter -     Chr4:611797     1.15621992E8    45.5 m           23.0 s       31.0%     2.4 h     101.3 m 
INFO  16:16:47,372 ProgressMeter -    Chr4:1794664     1.15621992E8    46.0 m           23.0 s       31.3%     2.4 h     101.0 m 
INFO  16:17:17,373 ProgressMeter -    Chr4:2904750     1.15621992E8    46.5 m           24.0 s       31.6%     2.5 h     100.7 m 
INFO  16:17:47,375 ProgressMeter -    Chr4:4300470     1.15621992E8    47.0 m           24.0 s       32.0%     2.5 h     100.0 m 
INFO  16:18:17,376 ProgressMeter -    Chr4:5327181     1.15621992E8    47.5 m           24.0 s       32.2%     2.5 h      99.8 m 
INFO  16:18:47,377 ProgressMeter -    Chr4:6463793     1.15621992E8    48.0 m           24.0 s       32.5%     2.5 h      99.5 m 
INFO  16:19:17,379 ProgressMeter -    Chr4:7918009     1.15621992E8    48.5 m           25.0 s       32.9%     2.5 h      98.8 m 
INFO  16:19:47,381 ProgressMeter -    Chr4:9423943     1.15621992E8    49.0 m           25.0 s       33.3%     2.4 h      98.0 m 
INFO  16:20:17,381 ProgressMeter -   Chr4:10891631     1.15621992E8    49.5 m           25.0 s       33.7%     2.4 h      97.3 m 
INFO  16:20:47,382 ProgressMeter -   Chr4:12071339     1.15621992E8    50.0 m           25.0 s       34.0%     2.4 h      96.9 m 
INFO  16:21:17,384 ProgressMeter -   Chr4:13523074     1.15621992E8    50.5 m           26.0 s       34.4%     2.4 h      96.2 m 
INFO  16:21:47,385 ProgressMeter -   Chr4:15297578     1.15621992E8    51.0 m           26.0 s       34.9%     2.4 h      95.1 m 
INFO  16:22:17,387 ProgressMeter -   Chr4:17020946     1.15621992E8    51.5 m           26.0 s       35.4%     2.4 h      94.1 m 
INFO  16:22:57,388 ProgressMeter -   Chr4:19399310     1.15621992E8    52.2 m           27.0 s       36.0%     2.4 h      92.8 m 
INFO  16:23:27,388 ProgressMeter -   Chr4:20578218     1.15621992E8    52.7 m           27.0 s       36.3%     2.4 h      92.4 m 
INFO  16:23:57,389 ProgressMeter -   Chr4:22089572     1.15621992E8    53.2 m           27.0 s       36.7%     2.4 h      91.6 m 
INFO  16:24:27,391 ProgressMeter -   Chr4:23417226     1.15621992E8    53.7 m           27.0 s       37.1%     2.4 h      91.1 m 
INFO  16:24:57,392 ProgressMeter -   Chr4:24724368     1.15621992E8    54.2 m           28.0 s       37.4%     2.4 h      90.6 m 
INFO  16:25:27,394 ProgressMeter -   Chr4:26363076     1.15621992E8    54.7 m           28.0 s       37.9%     2.4 h      89.8 m 
INFO  16:25:57,396 ProgressMeter -   Chr4:27647062     1.15621992E8    55.2 m           28.0 s       38.2%     2.4 h      89.3 m 
INFO  16:26:27,396 ProgressMeter -   Chr4:29272887     1.15621992E8    55.7 m           28.0 s       38.6%     2.4 h      88.4 m 
INFO  16:26:57,397 ProgressMeter -   Chr4:30642720     1.15621992E8    56.2 m           29.0 s       39.0%     2.4 h      87.9 m 
INFO  16:27:27,398 ProgressMeter -   Chr4:32261611     1.15621992E8    56.7 m           29.0 s       39.4%     2.4 h      87.1 m 
INFO  16:27:57,399 ProgressMeter -   Chr4:33974425     1.15621992E8    57.2 m           29.0 s       39.9%     2.4 h      86.2 m 
INFO  16:28:27,400 ProgressMeter -     Chr5:134794     1.51124686E8    57.7 m           22.0 s       40.3%     2.4 h      85.3 m 
INFO  16:28:57,402 ProgressMeter -    Chr5:1437322     1.51124686E8    58.2 m           23.0 s       40.7%     2.4 h      84.8 m 
INFO  16:29:27,403 ProgressMeter -    Chr5:2764766     1.51124686E8    58.7 m           23.0 s       41.0%     2.4 h      84.3 m 
INFO  16:29:57,404 ProgressMeter -    Chr5:4160695     1.51124686E8    59.2 m           23.0 s       41.4%     2.4 h      83.8 m 
INFO  16:30:27,405 ProgressMeter -    Chr5:5620764     1.51124686E8    59.7 m           23.0 s       41.8%     2.4 h      83.1 m 
INFO  16:30:57,406 ProgressMeter -    Chr5:6797737     1.51124686E8    60.2 m           23.0 s       42.1%     2.4 h      82.7 m 
INFO  16:31:27,407 ProgressMeter -    Chr5:7874177     1.51124686E8    60.7 m           24.0 s       42.4%     2.4 h      82.5 m 
INFO  16:31:57,408 ProgressMeter -    Chr5:8990167     1.51124686E8    61.2 m           24.0 s       42.7%     2.4 h      82.1 m 
INFO  16:32:27,409 ProgressMeter -   Chr5:10721148     1.51124686E8    61.7 m           24.0 s       43.1%     2.4 h      81.3 m 
INFO  16:32:57,410 ProgressMeter -   Chr5:12267908     1.51124686E8    62.2 m           24.0 s       43.6%     2.4 h      80.5 m 
INFO  16:33:27,411 ProgressMeter -   Chr5:13723966     1.51124686E8    62.7 m           24.0 s       43.9%     2.4 h      79.9 m 
INFO  16:33:57,412 ProgressMeter -   Chr5:14530048     1.51124686E8    63.2 m           25.0 s       44.2%     2.4 h      79.9 m 
INFO  16:34:27,413 ProgressMeter -   Chr5:15942766     1.51124686E8    63.7 m           25.0 s       44.5%     2.4 h      79.3 m 
INFO  16:34:57,415 ProgressMeter -   Chr5:17027738     1.51124686E8    64.2 m           25.0 s       44.8%     2.4 h      79.0 m 
INFO  16:35:27,416 ProgressMeter -   Chr5:18134547     1.51124686E8    64.7 m           25.0 s       45.1%     2.4 h      78.6 m 
INFO  16:35:57,417 ProgressMeter -   Chr5:19290883     1.51124686E8    65.2 m           25.0 s       45.4%     2.4 h      78.3 m 
INFO  16:36:27,418 ProgressMeter -   Chr5:20468830     1.51124686E8    65.7 m           26.0 s       45.7%     2.4 h      77.9 m 
INFO  16:36:57,419 ProgressMeter -   Chr5:21845363     1.51124686E8    66.2 m           26.0 s       46.1%     2.4 h      77.3 m 
INFO  16:37:27,420 ProgressMeter -   Chr5:23289011     1.51124686E8    66.7 m           26.0 s       46.5%     2.4 h      76.7 m 
INFO  16:37:57,422 ProgressMeter -   Chr5:24637425     1.51124686E8    67.2 m           26.0 s       46.9%     2.4 h      76.2 m 
INFO  16:38:27,423 ProgressMeter -   Chr5:25952467     1.51124686E8    67.7 m           26.0 s       47.2%     2.4 h      75.7 m 
INFO  16:38:57,424 ProgressMeter -   Chr5:27241047     1.51124686E8    68.2 m           27.0 s       47.6%     2.4 h      75.2 m 
INFO  16:39:27,425 ProgressMeter -   Chr5:28509385     1.51124686E8    68.7 m           27.0 s       47.9%     2.4 h      74.7 m 
INFO  16:39:57,426 ProgressMeter -   Chr5:29912809     1.51124686E8    69.2 m           27.0 s       48.3%     2.4 h      74.1 m 
INFO  16:40:27,428 ProgressMeter -    Chr6:1414560      1.8108312E8    69.7 m           23.0 s       48.7%     2.4 h      73.5 m 
INFO  16:40:57,429 ProgressMeter -    Chr6:3032755      1.8108312E8    70.2 m           23.0 s       49.1%     2.4 h      72.8 m 
INFO  16:41:27,430 ProgressMeter -    Chr6:4343132      1.8108312E8    70.7 m           23.0 s       49.4%     2.4 h      72.3 m 
INFO  16:41:57,431 ProgressMeter -    Chr6:6061353      1.8108312E8    71.2 m           23.0 s       49.9%     2.4 h      71.5 m 
INFO  16:42:27,434 ProgressMeter -    Chr6:7330428      1.8108312E8    71.7 m           23.0 s       50.2%     2.4 h      71.0 m 
INFO  16:42:57,435 ProgressMeter -    Chr6:8962829      1.8108312E8    72.2 m           23.0 s       50.7%     2.4 h      70.3 m 
INFO  16:43:27,436 ProgressMeter -   Chr6:10161840      1.8108312E8    72.7 m           24.0 s       51.0%     2.4 h      69.9 m 
INFO  16:43:57,439 ProgressMeter -   Chr6:11473062      1.8108312E8    73.2 m           24.0 s       51.3%     2.4 h      69.4 m 
INFO  16:44:27,440 ProgressMeter -   Chr6:12892293      1.8108312E8    73.7 m           24.0 s       51.7%     2.4 h      68.8 m 
INFO  16:44:57,441 ProgressMeter -   Chr6:13812386      1.8108312E8    74.2 m           24.0 s       52.0%     2.4 h      68.6 m 
INFO  16:45:27,442 ProgressMeter -   Chr6:14703407      1.8108312E8    74.7 m           24.0 s       52.2%     2.4 h      68.4 m 
INFO  16:45:57,443 ProgressMeter -   Chr6:15412696      1.8108312E8    75.2 m           24.0 s       52.4%     2.4 h      68.3 m 
INFO  16:46:27,444 ProgressMeter -   Chr6:16327467      1.8108312E8    75.7 m           25.0 s       52.6%     2.4 h      68.1 m 
INFO  16:46:57,445 ProgressMeter -   Chr6:17341137      1.8108312E8    76.2 m           25.0 s       52.9%     2.4 h      67.8 m 
INFO  16:47:27,446 ProgressMeter -   Chr6:18882832      1.8108312E8    76.7 m           25.0 s       53.3%     2.4 h      67.1 m 
INFO  16:47:57,447 ProgressMeter -   Chr6:20081230      1.8108312E8    77.2 m           25.0 s       53.6%     2.4 h      66.7 m 
INFO  16:48:27,448 ProgressMeter -   Chr6:21315532      1.8108312E8    77.7 m           25.0 s       54.0%     2.4 h      66.3 m 
INFO  16:48:57,449 ProgressMeter -   Chr6:22641975      1.8108312E8    78.2 m           25.0 s       54.3%     2.4 h      65.8 m 
INFO  16:49:27,450 ProgressMeter -   Chr6:23794992      1.8108312E8    78.7 m           26.0 s       54.6%     2.4 h      65.4 m 
INFO  16:49:57,451 ProgressMeter -   Chr6:25206902      1.8108312E8    79.2 m           26.0 s       55.0%     2.4 h      64.8 m 
INFO  16:50:27,452 ProgressMeter -   Chr6:26480882      1.8108312E8    79.7 m           26.0 s       55.3%     2.4 h      64.3 m 
INFO  16:50:57,453 ProgressMeter -   Chr6:27691955      1.8108312E8    80.2 m           26.0 s       55.7%     2.4 h      63.9 m 
INFO  16:51:37,454 ProgressMeter -   Chr6:29398196      1.8108312E8    80.8 m           26.0 s       56.1%     2.4 h      63.2 m 
INFO  16:52:07,455 ProgressMeter -   Chr6:30959387      1.8108312E8    81.3 m           26.0 s       56.5%     2.4 h      62.5 m 
INFO  16:52:37,456 ProgressMeter -     Chr7:946437     2.12331907E8    81.8 m           23.0 s       56.9%     2.4 h      62.1 m 
INFO  16:53:17,457 ProgressMeter -    Chr7:2933871     2.12331907E8    82.5 m           23.0 s       57.4%     2.4 h      61.3 m 
INFO  16:53:47,458 ProgressMeter -    Chr7:4817558     2.12331907E8    83.0 m           23.0 s       57.9%     2.4 h      60.4 m 
INFO  16:54:27,459 ProgressMeter -    Chr7:6636169     2.12331907E8    83.7 m           23.0 s       58.4%     2.4 h      59.7 m 
INFO  16:54:57,460 ProgressMeter -    Chr7:7772966     2.12331907E8    84.2 m           23.0 s       58.7%     2.4 h      59.3 m 
INFO  16:55:27,461 ProgressMeter -    Chr7:8728649     2.12331907E8    84.7 m           23.0 s       58.9%     2.4 h      59.0 m 
INFO  16:55:57,462 ProgressMeter -    Chr7:9603623     2.12331907E8    85.2 m           24.0 s       59.2%     2.4 h      58.8 m 
INFO  16:56:27,463 ProgressMeter -   Chr7:10859985     2.12331907E8    85.7 m           24.0 s       59.5%     2.4 h      58.3 m 
INFO  16:56:57,464 ProgressMeter -   Chr7:11752043     2.12331907E8    86.2 m           24.0 s       59.7%     2.4 h      58.1 m 
INFO  16:57:27,466 ProgressMeter -   Chr7:13225157     2.12331907E8    86.7 m           24.0 s       60.1%     2.4 h      57.5 m 
INFO  16:57:57,467 ProgressMeter -   Chr7:14652204     2.12331907E8    87.2 m           24.0 s       60.5%     2.4 h      56.9 m 
INFO  16:58:27,468 ProgressMeter -   Chr7:15820918     2.12331907E8    87.7 m           24.0 s       60.8%     2.4 h      56.5 m 
INFO  16:58:57,469 ProgressMeter -   Chr7:16949526     2.12331907E8    88.2 m           24.0 s       61.1%     2.4 h      56.1 m 
INFO  16:59:27,471 ProgressMeter -   Chr7:18441788     2.12331907E8    88.7 m           25.0 s       61.5%     2.4 h      55.5 m 
INFO  16:59:57,471 ProgressMeter -   Chr7:19772588     2.12331907E8    89.2 m           25.0 s       61.9%     2.4 h      54.9 m 
INFO  17:00:27,473 ProgressMeter -   Chr7:20980173     2.12331907E8    89.7 m           25.0 s       62.2%     2.4 h      54.5 m 
INFO  17:01:07,474 ProgressMeter -   Chr7:22329567     2.12331907E8    90.3 m           25.0 s       62.6%     2.4 h      54.1 m 
INFO  17:01:37,476 ProgressMeter -   Chr7:23602090     2.12331907E8    90.8 m           25.0 s       62.9%     2.4 h      53.6 m 
INFO  17:02:07,477 ProgressMeter -   Chr7:24926924     2.12331907E8    91.3 m           25.0 s       63.3%     2.4 h      53.1 m 
INFO  17:02:37,480 ProgressMeter -   Chr7:26037062     2.12331907E8    91.8 m           25.0 s       63.5%     2.4 h      52.7 m 
INFO  17:03:07,481 ProgressMeter -   Chr7:27409315     2.12331907E8    92.3 m           26.0 s       63.9%     2.4 h      52.1 m 
INFO  17:03:37,482 ProgressMeter -   Chr7:29047768     2.12331907E8    92.8 m           26.0 s       64.4%     2.4 h      51.4 m 
INFO  17:04:07,484 ProgressMeter -     Chr8:501135     2.42029528E8    93.3 m           23.0 s       64.7%     2.4 h      51.0 m 
INFO  17:04:37,484 ProgressMeter -    Chr8:2077126     2.42029528E8    93.8 m           23.0 s       65.1%     2.4 h      50.4 m 
INFO  17:05:07,485 ProgressMeter -    Chr8:3633666     2.42029528E8    94.3 m           23.0 s       65.5%     2.4 h      49.7 m 
INFO  17:05:37,486 ProgressMeter -    Chr8:4865397     2.42029528E8    94.8 m           23.0 s       65.8%     2.4 h      49.2 m 
INFO  17:06:07,487 ProgressMeter -    Chr8:6217451     2.42029528E8    95.3 m           23.0 s       66.2%     2.4 h      48.7 m 
INFO  17:06:37,488 ProgressMeter -    Chr8:7776014     2.42029528E8    95.8 m           23.0 s       66.6%     2.4 h      48.1 m 
INFO  17:07:07,489 ProgressMeter -    Chr8:8885714     2.42029528E8    96.3 m           23.0 s       66.9%     2.4 h      47.7 m 
INFO  17:07:47,490 ProgressMeter -   Chr8:10604256     2.42029528E8    97.0 m           24.0 s       67.4%     2.4 h      47.0 m 
INFO  17:08:17,491 ProgressMeter -   Chr8:11898203     2.42029528E8    97.5 m           24.0 s       67.7%     2.4 h      46.5 m 
INFO  17:08:57,492 ProgressMeter -   Chr8:14187313     2.42029528E8    98.2 m           24.0 s       68.3%     2.4 h      45.5 m 
INFO  17:09:27,493 ProgressMeter -   Chr8:15698385     2.42029528E8    98.7 m           24.0 s       68.7%     2.4 h      44.9 m 
INFO  17:09:57,494 ProgressMeter -   Chr8:16967275     2.42029528E8    99.2 m           24.0 s       69.0%     2.4 h      44.5 m 
INFO  17:10:27,496 ProgressMeter -   Chr8:18078965     2.42029528E8    99.7 m           24.0 s       69.3%     2.4 h      44.1 m 
INFO  17:10:57,497 ProgressMeter -   Chr8:19277375     2.42029528E8   100.2 m           24.0 s       69.7%     2.4 h      43.6 m 
INFO  17:11:27,498 ProgressMeter -   Chr8:20593082     2.42029528E8   100.7 m           24.0 s       70.0%     2.4 h      43.1 m 
INFO  17:11:57,499 ProgressMeter -   Chr8:21787881     2.42029528E8   101.2 m           25.0 s       70.3%     2.4 h      42.7 m 
INFO  17:12:27,500 ProgressMeter -   Chr8:22957931     2.42029528E8   101.7 m           25.0 s       70.6%     2.4 h      42.2 m 
INFO  17:12:57,502 ProgressMeter -   Chr8:24325332     2.42029528E8   102.2 m           25.0 s       71.0%     2.4 h      41.7 m 
INFO  17:13:27,503 ProgressMeter -   Chr8:25733739     2.42029528E8   102.7 m           25.0 s       71.4%     2.4 h      41.2 m 
INFO  17:13:57,504 ProgressMeter -   Chr8:27231302     2.42029528E8   103.2 m           25.0 s       71.8%     2.4 h      40.6 m 
INFO  17:14:27,505 ProgressMeter -     Chr9:128994      2.7047255E8   103.7 m           22.0 s       72.1%     2.4 h      40.0 m 
INFO  17:14:57,506 ProgressMeter -    Chr9:1317666      2.7047255E8   104.2 m           23.0 s       72.5%     2.4 h      39.6 m 
INFO  17:15:27,507 ProgressMeter -    Chr9:2430312      2.7047255E8   104.7 m           23.0 s       72.8%     2.4 h      39.2 m 
INFO  17:15:57,508 ProgressMeter -    Chr9:3744180      2.7047255E8   105.2 m           23.0 s       73.1%     2.4 h      38.7 m 
INFO  17:16:27,509 ProgressMeter -    Chr9:5121176      2.7047255E8   105.7 m           23.0 s       73.5%     2.4 h      38.2 m 
INFO  17:16:57,511 ProgressMeter -    Chr9:6346858      2.7047255E8   106.2 m           23.0 s       73.8%     2.4 h      37.7 m 
INFO  17:17:27,513 ProgressMeter -    Chr9:7784728      2.7047255E8   106.7 m           23.0 s       74.2%     2.4 h      37.1 m 
INFO  17:17:57,514 ProgressMeter -    Chr9:9310241      2.7047255E8   107.2 m           23.0 s       74.6%     2.4 h      36.5 m 
INFO  17:18:27,516 ProgressMeter -   Chr9:10526055      2.7047255E8   107.7 m           23.0 s       74.9%     2.4 h      36.1 m 
INFO  17:18:57,517 ProgressMeter -   Chr9:11945699      2.7047255E8   108.2 m           23.0 s       75.3%     2.4 h      35.5 m 
INFO  17:19:27,518 ProgressMeter -   Chr9:13248304      2.7047255E8   108.7 m           24.0 s       75.6%     2.4 h      35.0 m 
INFO  17:19:57,519 ProgressMeter -   Chr9:14567083      2.7047255E8   109.2 m           24.0 s       76.0%     2.4 h      34.5 m 
INFO  17:20:27,520 ProgressMeter -   Chr9:15697424      2.7047255E8   109.7 m           24.0 s       76.3%     2.4 h      34.1 m 
INFO  17:20:57,522 ProgressMeter -   Chr9:16940389      2.7047255E8   110.2 m           24.0 s       76.6%     2.4 h      33.6 m 
INFO  17:21:37,523 ProgressMeter -   Chr9:18618344      2.7047255E8   110.8 m           24.0 s       77.1%     2.4 h      33.0 m 
INFO  17:22:07,524 ProgressMeter -   Chr9:20000740      2.7047255E8   111.3 m           24.0 s       77.4%     2.4 h      32.4 m 
INFO  17:22:37,525 ProgressMeter -   Chr9:21109145      2.7047255E8   111.8 m           24.0 s       77.7%     2.4 h      32.0 m 
INFO  17:23:07,527 ProgressMeter -   Chr9:22351967      2.7047255E8   112.3 m           24.0 s       78.1%     2.4 h      31.6 m 
INFO  17:23:37,528 ProgressMeter -    Chr10:719565      2.9348527E8   112.8 m           23.0 s       78.4%     2.4 h      31.0 m 
INFO  17:24:07,529 ProgressMeter -   Chr10:1846611      2.9348527E8   113.3 m           23.0 s       78.7%     2.4 h      30.6 m 
INFO  17:24:37,530 ProgressMeter -   Chr10:2954883      2.9348527E8   113.8 m           23.0 s       79.0%     2.4 h      30.2 m 
INFO  17:25:07,531 ProgressMeter -   Chr10:3588579      2.9348527E8   114.3 m           23.0 s       79.2%     2.4 h      30.0 m 
INFO  17:25:37,533 ProgressMeter -   Chr10:4672673      2.9348527E8   114.8 m           23.0 s       79.5%     2.4 h      29.6 m 
INFO  17:26:07,534 ProgressMeter -   Chr10:5129033      2.9348527E8   115.3 m           23.0 s       79.6%     2.4 h      29.5 m 
INFO  17:26:37,535 ProgressMeter -   Chr10:5719213      2.9348527E8   115.8 m           23.0 s       79.8%     2.4 h      29.4 m 
INFO  17:27:07,537 ProgressMeter -   Chr10:7015749      2.9348527E8   116.3 m           23.0 s       80.1%     2.4 h      28.9 m 
INFO  17:27:37,538 ProgressMeter -   Chr10:8064680      2.9348527E8   116.8 m           23.0 s       80.4%     2.4 h      28.5 m 
INFO  17:28:07,539 ProgressMeter -   Chr10:9264960      2.9348527E8   117.3 m           23.0 s       80.7%     2.4 h      28.0 m 
INFO  17:28:37,540 ProgressMeter -  Chr10:10491691      2.9348527E8   117.8 m           24.0 s       81.0%     2.4 h      27.6 m 
INFO  17:29:07,541 ProgressMeter -  Chr10:11842847      2.9348527E8   118.3 m           24.0 s       81.4%     2.4 h      27.0 m 
INFO  17:29:37,543 ProgressMeter -  Chr10:12958421      2.9348527E8   118.8 m           24.0 s       81.7%     2.4 h      26.6 m 
INFO  17:30:07,545 ProgressMeter -  Chr10:13960095      2.9348527E8   119.3 m           24.0 s       82.0%     2.4 h      26.3 m 
INFO  17:30:37,546 ProgressMeter -  Chr10:15244209      2.9348527E8   119.8 m           24.0 s       82.3%     2.4 h      25.8 m 
INFO  17:31:07,548 ProgressMeter -  Chr10:16412506      2.9348527E8     2.0 h           24.0 s       82.6%     2.4 h      25.3 m 
INFO  17:31:37,550 ProgressMeter -  Chr10:17702673      2.9348527E8     2.0 h           24.0 s       83.0%     2.4 h      24.8 m 
INFO  17:32:07,551 ProgressMeter -  Chr10:18879207      2.9348527E8     2.0 h           24.0 s       83.3%     2.4 h      24.4 m 
INFO  17:32:37,553 ProgressMeter -  Chr10:20218620      2.9348527E8     2.0 h           24.0 s       83.6%     2.4 h      23.8 m 
INFO  17:33:07,555 ProgressMeter -  Chr10:21837923      2.9348527E8     2.0 h           25.0 s       84.1%     2.4 h      23.2 m 
INFO  17:33:37,557 ProgressMeter -    Chr11:461966     3.16692557E8     2.0 h           23.0 s       84.6%     2.4 h      22.4 m 
INFO  17:34:07,559 ProgressMeter -   Chr11:1933142     3.16692557E8     2.1 h           23.0 s       84.9%     2.4 h      21.9 m 
INFO  17:34:37,562 ProgressMeter -   Chr11:3281314     3.16692557E8     2.1 h           23.0 s       85.3%     2.4 h      21.3 m 
INFO  17:35:07,563 ProgressMeter -   Chr11:4822557     3.16692557E8     2.1 h           23.0 s       85.7%     2.4 h      20.7 m 
INFO  17:35:37,565 ProgressMeter -   Chr11:6255689     3.16692557E8     2.1 h           23.0 s       86.1%     2.4 h      20.2 m 
INFO  17:36:07,566 ProgressMeter -   Chr11:7926139     3.16692557E8     2.1 h           23.0 s       86.5%     2.4 h      19.5 m 
INFO  17:36:37,568 ProgressMeter -   Chr11:9289157     3.16692557E8     2.1 h           23.0 s       86.9%     2.4 h      19.0 m 
INFO  17:37:07,571 ProgressMeter -  Chr11:10693303     3.16692557E8     2.1 h           23.0 s       87.3%     2.4 h      18.4 m 
INFO  17:37:37,573 ProgressMeter -  Chr11:11690075     3.16692557E8     2.1 h           24.0 s       87.5%     2.4 h      18.0 m 
INFO  17:38:07,574 ProgressMeter -  Chr11:13085088     3.16692557E8     2.1 h           24.0 s       87.9%     2.4 h      17.5 m 
INFO  17:38:37,575 ProgressMeter -  Chr11:13945213     3.16692557E8     2.1 h           24.0 s       88.1%     2.4 h      17.2 m 
INFO  17:39:07,577 ProgressMeter -  Chr11:15125037     3.16692557E8     2.1 h           24.0 s       88.5%     2.4 h      16.7 m 
INFO  17:39:37,578 ProgressMeter -  Chr11:16142872     3.16692557E8     2.1 h           24.0 s       88.7%     2.4 h      16.4 m 
INFO  17:40:07,579 ProgressMeter -  Chr11:17412600     3.16692557E8     2.2 h           24.0 s       89.1%     2.4 h      15.9 m 
INFO  17:40:37,581 ProgressMeter -  Chr11:18586126     3.16692557E8     2.2 h           24.0 s       89.4%     2.4 h      15.4 m 
INFO  17:41:07,582 ProgressMeter -  Chr11:19881548     3.16692557E8     2.2 h           24.0 s       89.7%     2.4 h      14.9 m 
INFO  17:41:37,584 ProgressMeter -  Chr11:21388113     3.16692557E8     2.2 h           24.0 s       90.1%     2.4 h      14.3 m 
INFO  17:42:07,585 ProgressMeter -  Chr11:22729574     3.16692557E8     2.2 h           24.0 s       90.5%     2.4 h      13.8 m 
INFO  17:42:37,587 ProgressMeter -  Chr11:24440788     3.16692557E8     2.2 h           24.0 s       90.9%     2.4 h      13.1 m 
INFO  17:43:07,588 ProgressMeter -  Chr11:25648761     3.16692557E8     2.2 h           25.0 s       91.3%     2.4 h      12.7 m 
INFO  17:43:37,589 ProgressMeter -  Chr11:26599304     3.16692557E8     2.2 h           25.0 s       91.5%     2.4 h      12.3 m 
INFO  17:44:07,590 ProgressMeter -  Chr11:27573872     3.16692557E8     2.2 h           25.0 s       91.8%     2.4 h      11.9 m 
INFO  17:44:37,591 ProgressMeter -  Chr11:28876367     3.16692557E8     2.2 h           25.0 s       92.1%     2.4 h      11.4 m 
INFO  17:45:07,593 ProgressMeter -   Chr12:1209218     3.45713663E8     2.2 h           23.0 s       92.5%     2.4 h      10.9 m 
INFO  17:45:37,596 ProgressMeter -   Chr12:2729038     3.45713663E8     2.2 h           23.0 s       92.9%     2.4 h      10.3 m 
INFO  17:46:07,598 ProgressMeter -   Chr12:4052833     3.45713663E8     2.3 h           23.0 s       93.2%     2.4 h       9.8 m 
INFO  17:46:37,599 ProgressMeter -   Chr12:5777580     3.45713663E8     2.3 h           23.0 s       93.7%     2.4 h       9.1 m 
INFO  17:47:07,600 ProgressMeter -   Chr12:7540976     3.45713663E8     2.3 h           23.0 s       94.2%     2.4 h       8.4 m 
INFO  17:47:47,601 ProgressMeter -   Chr12:9562670     3.45713663E8     2.3 h           23.0 s       94.7%     2.4 h       7.6 m 
INFO  17:48:27,602 ProgressMeter -  Chr12:11556757     3.45713663E8     2.3 h           23.0 s       95.2%     2.4 h       6.9 m 
INFO  17:49:07,603 ProgressMeter -  Chr12:13470591     3.45713663E8     2.3 h           24.0 s       95.8%     2.4 h       6.1 m 
INFO  17:49:37,604 ProgressMeter -  Chr12:14492508     3.45713663E8     2.3 h           24.0 s       96.0%     2.4 h       5.7 m 
INFO  17:50:07,604 ProgressMeter -  Chr12:15828476     3.45713663E8     2.3 h           24.0 s       96.4%     2.4 h       5.2 m 
INFO  17:50:37,605 ProgressMeter -  Chr12:17532937     3.45713663E8     2.3 h           24.0 s       96.8%     2.4 h       4.6 m 
INFO  17:51:07,606 ProgressMeter -  Chr12:19185490     3.45713663E8     2.3 h           24.0 s       97.3%     2.4 h       3.9 m 
INFO  17:51:37,607 ProgressMeter -  Chr12:21130745     3.45713663E8     2.3 h           24.0 s       97.8%     2.4 h       3.2 m 
INFO  17:52:07,608 ProgressMeter -  Chr12:22609659     3.45713663E8     2.4 h           24.0 s       98.2%     2.4 h       2.6 m 
INFO  17:52:37,609 ProgressMeter -  Chr12:24355512     3.45713663E8     2.4 h           24.0 s       98.7%     2.4 h     115.0 s 
INFO  17:53:07,610 ProgressMeter -  Chr12:25791181     3.45713663E8     2.4 h           24.0 s       99.0%     2.4 h      82.0 s 
INFO  17:53:37,611 ProgressMeter -  Chr12:27223801     3.45713663E8     2.4 h           24.0 s       99.4%     2.4 h      49.0 s 
INFO  17:54:07,613 ProgressMeter -    ChrUn:223298       3.744627E8     2.4 h           22.0 s       99.9%     2.4 h       9.0 s 
Time spent in setup for JNI call : 0.794366004
Total compute time in PairHMM computeLikelihoods() : 201.122848072
INFO  17:54:23,040 HaplotypeCaller - Ran local assembly on 262232 active regions 
INFO  17:54:24,897 ProgressMeter -            done     3.75096285E8     2.4 h           22.0 s      100.0%     2.4 h       0.0 s 
INFO  17:54:24,898 ProgressMeter - Total runtime 8617.64 secs, 143.63 min, 2.39 hours 
INFO  17:54:24,898 MicroScheduler - 1411968 reads were filtered out during the traversal out of approximately 5550596 total reads (25.44%) 
INFO  17:54:24,898 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter 
INFO  17:54:24,899 MicroScheduler -   -> 0 reads (0.00% of total) failing DuplicateReadFilter 
INFO  17:54:24,899 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter 
INFO  17:54:24,899 MicroScheduler -   -> 1410211 reads (25.41% of total) failing HCMappingQualityFilter 
INFO  17:54:24,899 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter 
INFO  17:54:24,899 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter 
INFO  17:54:24,899 MicroScheduler -   -> 1757 reads (0.03% of total) failing NotPrimaryAlignmentFilter 
INFO  17:54:24,900 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter 
WARN  17:54:25,858 RestStorageService - Error Response: PUT '/kwZWG4ptrcSSWh6aigM3iyYD1bVrgzn4.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 415, x-amz-meta-md5-hash: 188b7d62a44ca209abd20f9581002610, Content-Type: application/octet-stream, Content-MD5: GIt9YqRMogmr0g+VgQAmEA==, Date: Thu, 28 Jun 2018 15:54:25 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:LrkdyrniBWf8GLVkIbIcsYjiPCM=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: D06B1717E72F0271, x-amz-id-2: YCb1B2r59KXcJn3qi/5QrYAH/0AyjlST/gWA6sIUjvyFajFAwkI2LBcuzQv1ecYvHtuByxIMNr4=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Thu, 28 Jun 2018 16:53:12 GMT, Connection: close, Server: AmazonS3] 
WARN  17:54:26,658 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  17:54:26,659 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3527 seconds. Retrying connection. 
INFO  17:54:27,180 GATKRunReport - Uploaded run statistics report to AWS S3 
[adiouf@node19 test8_3_1_HaplotypeCaller]$ ls
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_misencBQSallowed_raw_snp_indels.vcf
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_misencBQSallowed_raw_snp_indels.vcf.idx
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf.idx
[adiouf@node19 test8_3_1_HaplotypeCaller]$ 
```