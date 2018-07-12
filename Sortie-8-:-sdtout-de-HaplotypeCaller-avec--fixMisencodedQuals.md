```
INFO  21:31:36,246 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  21:31:36,248 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 
INFO  21:31:36,248 HelpFormatter - Copyright (c) 2010 The Broad Institute 
INFO  21:31:36,248 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk 
INFO  21:31:36,252 HelpFormatter - Program Args: -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -rf BadCigar 
INFO  21:31:36,257 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  21:31:36,258 HelpFormatter - Date/Time: 2018/06/27 21:31:36 
INFO  21:31:36,258 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  21:31:36,258 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  21:31:36,314 GenomeAnalysisEngine - Strictness is SILENT 
INFO  21:31:36,422 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 250 
INFO  21:31:36,428 SAMDataSource$SAMReaders - Initializing SAMRecords in serial 
INFO  21:31:36,439 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.01 
INFO  21:31:36,445 HCMappingQualityFilter - Filtering out reads with MAPQ < 20 
INFO  21:31:36,507 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files 
INFO  21:31:36,594 GenomeAnalysisEngine - Done preparing for traversal 
INFO  21:31:36,595 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  21:31:36,595 ProgressMeter -                 |      processed |    time |         per 1M |           |   total | remaining 
INFO  21:31:36,595 ProgressMeter -        Location | active regions | elapsed | active regions | completed | runtime |   runtime 
INFO  21:31:36,596 HaplotypeCaller - Disabling physical phasing, which is supported only for reference-model confidence output 
INFO  21:31:36,678 HaplotypeCaller - Using global mismapping rate of 45 => -4.5 in log10 likelihood units 
Using AVX accelerated implementation of PairHMM
INFO  21:31:37,406 VectorLoglessPairHMM - libVectorLoglessPairHMM unpacked successfully from GATK jar file 
INFO  21:31:37,407 VectorLoglessPairHMM - Using vectorized implementation of PairHMM 
INFO  21:32:06,599 ProgressMeter -    Chr1:1299288              0.0    30.0 s           49.6 w        0.3%     2.4 h       2.4 h 
INFO  21:32:36,601 ProgressMeter -    Chr1:2518181              0.0    60.0 s           99.2 w        0.7%     2.5 h       2.5 h 
INFO  21:33:06,603 ProgressMeter -    Chr1:3877184              0.0    90.0 s          148.8 w        1.0%     2.4 h       2.4 h 
INFO  21:33:36,605 ProgressMeter -    Chr1:5410156              0.0   120.0 s          198.4 w        1.4%     2.3 h       2.3 h 
INFO  21:34:06,609 ProgressMeter -    Chr1:6887398              0.0     2.5 m          248.0 w        1.8%     2.3 h       2.2 h 
INFO  21:34:36,610 ProgressMeter -    Chr1:8267229              0.0     3.0 m          297.6 w        2.2%     2.3 h       2.2 h 
INFO  21:35:06,611 ProgressMeter -    Chr1:9956664              0.0     3.5 m          347.2 w        2.7%     2.2 h       2.1 h 
INFO  21:35:36,612 ProgressMeter -   Chr1:11331012              0.0     4.0 m          396.9 w        3.0%     2.2 h       2.1 h 
INFO  21:36:06,613 ProgressMeter -   Chr1:12631866              0.0     4.5 m          446.5 w        3.4%     2.2 h       2.2 h 
INFO  21:36:36,614 ProgressMeter -   Chr1:14044297              0.0     5.0 m          496.1 w        3.7%     2.2 h       2.1 h 
INFO  21:37:06,615 ProgressMeter -   Chr1:15445523              0.0     5.5 m          545.7 w        4.1%     2.2 h       2.1 h 
INFO  21:37:36,616 ProgressMeter -   Chr1:16674647              0.0     6.0 m          595.3 w        4.4%     2.2 h       2.1 h 
INFO  21:38:06,617 ProgressMeter -   Chr1:17976858              0.0     6.5 m          644.9 w        4.8%     2.3 h       2.2 h 
INFO  21:38:36,618 ProgressMeter -   Chr1:20027924              0.0     7.0 m          694.5 w        5.3%     2.2 h       2.1 h 
INFO  21:39:06,619 ProgressMeter -   Chr1:21911503              0.0     7.5 m          744.1 w        5.8%     2.1 h       2.0 h 
INFO  21:39:36,620 ProgressMeter -   Chr1:23155395              0.0     8.0 m          793.7 w        6.2%     2.2 h       2.0 h 
INFO  21:40:06,622 ProgressMeter -   Chr1:24444314              0.0     8.5 m          843.3 w        6.5%     2.2 h       2.0 h 
INFO  21:40:36,623 ProgressMeter -   Chr1:26017297              0.0     9.0 m          892.9 w        6.9%     2.2 h       2.0 h 
INFO  21:41:06,626 ProgressMeter -   Chr1:27667332              0.0     9.5 m          942.5 w        7.4%     2.1 h     119.3 m 
INFO  21:41:36,627 ProgressMeter -   Chr1:28955980              0.0    10.0 m          992.1 w        7.7%     2.2 h     119.5 m 
INFO  21:42:06,628 ProgressMeter -   Chr1:30404349              0.0    10.5 m         1041.7 w        8.1%     2.2 h     119.0 m 
INFO  21:42:36,630 ProgressMeter -   Chr1:31595209              0.0    11.0 m         1091.3 w        8.4%     2.2 h     119.6 m 
INFO  21:43:06,631 ProgressMeter -   Chr1:33063927              0.0    11.5 m         1140.9 w        8.8%     2.2 h     119.0 m 
INFO  21:43:36,632 ProgressMeter -   Chr1:34494473              0.0    12.0 m         1190.5 w        9.2%     2.2 h     118.5 m 
INFO  21:44:06,633 ProgressMeter -   Chr1:36011129              0.0    12.5 m         1240.1 w        9.6%     2.2 h     117.7 m 
INFO  21:44:36,634 ProgressMeter -   Chr1:37540998              0.0    13.0 m         1289.7 w       10.0%     2.2 h     116.9 m 
INFO  21:45:06,635 ProgressMeter -   Chr1:38909966              0.0    13.5 m         1339.4 w       10.4%     2.2 h     116.6 m 
INFO  21:45:46,636 ProgressMeter -   Chr1:40955117              0.0    14.2 m         1405.5 w       10.9%     2.2 h     115.6 m 
INFO  21:46:16,637 ProgressMeter -   Chr1:42831190              0.0    14.7 m         1455.1 w       11.4%     2.1 h     113.8 m 
INFO  21:46:46,638 ProgressMeter -    Chr2:1653278      4.3270923E7    15.2 m           21.0 s       12.0%     2.1 h     111.5 m 
INFO  21:47:16,639 ProgressMeter -    Chr2:3166608      4.3270923E7    15.7 m           21.0 s       12.4%     2.1 h     110.9 m 
INFO  21:47:46,641 ProgressMeter -    Chr2:4790910      4.3270923E7    16.2 m           22.0 s       12.8%     2.1 h     110.0 m 
INFO  21:48:16,644 ProgressMeter -    Chr2:6251048      4.3270923E7    16.7 m           23.0 s       13.2%     2.1 h     109.6 m 
INFO  21:48:46,645 ProgressMeter -    Chr2:7320520      4.3270923E7    17.2 m           23.0 s       13.5%     2.1 h     110.1 m 
INFO  21:49:16,646 ProgressMeter -    Chr2:8529443      4.3270923E7    17.7 m           24.0 s       13.8%     2.1 h     110.3 m 
INFO  21:49:46,647 ProgressMeter -   Chr2:10371023      4.3270923E7    18.2 m           25.0 s       14.3%     2.1 h     108.9 m 
INFO  21:50:16,648 ProgressMeter -   Chr2:11598072      4.3270923E7    18.7 m           25.0 s       14.6%     2.1 h     108.9 m 
INFO  21:50:46,649 ProgressMeter -   Chr2:12813866      4.3270923E7    19.2 m           26.0 s       15.0%     2.1 h     109.0 m 
INFO  21:51:16,650 ProgressMeter -   Chr2:13957178      4.3270923E7    19.7 m           27.0 s       15.3%     2.1 h     109.2 m 
INFO  21:51:46,651 ProgressMeter -   Chr2:15200299      4.3270923E7    20.2 m           27.0 s       15.6%     2.2 h     109.2 m 
INFO  21:52:16,653 ProgressMeter -   Chr2:16257633      4.3270923E7    20.7 m           28.0 s       15.9%     2.2 h     109.6 m 
INFO  21:52:46,655 ProgressMeter -   Chr2:17340351      4.3270923E7    21.2 m           29.0 s       16.2%     2.2 h     109.8 m 
INFO  21:53:16,656 ProgressMeter -   Chr2:18922919      4.3270923E7    21.7 m           30.0 s       16.6%     2.2 h     109.0 m 
INFO  21:53:46,658 ProgressMeter -   Chr2:20543824      4.3270923E7    22.2 m           30.0 s       17.0%     2.2 h     108.1 m 
INFO  21:54:16,659 ProgressMeter -   Chr2:21973723      4.3270923E7    22.7 m           31.0 s       17.4%     2.2 h     107.6 m 
INFO  21:54:46,660 ProgressMeter -   Chr2:23445070      4.3270923E7    23.2 m           32.0 s       17.8%     2.2 h     107.1 m 
INFO  21:55:16,661 ProgressMeter -   Chr2:24833391      4.3270923E7    23.7 m           32.0 s       18.2%     2.2 h     106.7 m 
INFO  21:55:46,662 ProgressMeter -   Chr2:26216654      4.3270923E7    24.2 m           33.0 s       18.5%     2.2 h     106.3 m 
INFO  21:56:16,663 ProgressMeter -   Chr2:27614403      4.3270923E7    24.7 m           34.0 s       18.9%     2.2 h     105.9 m 
INFO  21:56:46,668 ProgressMeter -   Chr2:29721539      4.3270923E7    25.2 m           34.0 s       19.5%     2.2 h     104.2 m 
INFO  21:57:16,672 ProgressMeter -   Chr2:31140813      4.3270923E7    25.7 m           35.0 s       19.8%     2.2 h     103.7 m 
INFO  21:57:46,673 ProgressMeter -   Chr2:32773153      4.3270923E7    26.2 m           36.0 s       20.3%     2.2 h     102.9 m 
INFO  21:58:16,674 ProgressMeter -   Chr2:34195546      4.3270923E7    26.7 m           36.0 s       20.7%     2.2 h     102.5 m 
INFO  21:58:46,675 ProgressMeter -   Chr2:35422346      4.3270923E7    27.2 m           37.0 s       21.0%     2.2 h     102.3 m 
INFO  21:59:16,676 ProgressMeter -    Chr3:1463321      7.9208173E7    27.7 m           20.0 s       21.5%     2.1 h     101.0 m 
INFO  21:59:46,678 ProgressMeter -    Chr3:2857116      7.9208173E7    28.2 m           21.0 s       21.9%     2.1 h     100.6 m 
INFO  22:00:16,679 ProgressMeter -    Chr3:4335366      7.9208173E7    28.7 m           21.0 s       22.3%     2.1 h     100.0 m 
INFO  22:00:46,680 ProgressMeter -    Chr3:5669263      7.9208173E7    29.2 m           22.0 s       22.6%     2.1 h      99.7 m 
INFO  22:01:16,681 ProgressMeter -    Chr3:7092888      7.9208173E7    29.7 m           22.0 s       23.0%     2.1 h      99.3 m 
INFO  22:01:46,682 ProgressMeter -    Chr3:8565244      7.9208173E7    30.2 m           22.0 s       23.4%     2.1 h      98.7 m 
INFO  22:02:16,684 ProgressMeter -    Chr3:9974578      7.9208173E7    30.7 m           23.0 s       23.8%     2.1 h      98.3 m 
INFO  22:02:46,686 ProgressMeter -   Chr3:11217051      7.9208173E7    31.2 m           23.0 s       24.1%     2.2 h      98.1 m 
INFO  22:03:16,687 ProgressMeter -   Chr3:12631692      7.9208173E7    31.7 m           23.0 s       24.5%     2.2 h      97.7 m 
INFO  22:03:46,688 ProgressMeter -   Chr3:13469472      7.9208173E7    32.2 m           24.0 s       24.7%     2.2 h      98.0 m 
INFO  22:04:16,689 ProgressMeter -   Chr3:14547255      7.9208173E7    32.7 m           24.0 s       25.0%     2.2 h      98.0 m 
INFO  22:04:46,690 ProgressMeter -   Chr3:15782922      7.9208173E7    33.2 m           25.0 s       25.3%     2.2 h      97.8 m 
INFO  22:05:16,692 ProgressMeter -   Chr3:17179804      7.9208173E7    33.7 m           25.0 s       25.7%     2.2 h      97.3 m 
INFO  22:05:46,693 ProgressMeter -   Chr3:18481030      7.9208173E7    34.2 m           25.0 s       26.0%     2.2 h      97.0 m 
INFO  22:06:16,694 ProgressMeter -   Chr3:19582619      7.9208173E7    34.7 m           26.0 s       26.3%     2.2 h      97.0 m 
INFO  22:06:46,695 ProgressMeter -   Chr3:20360920      7.9208173E7    35.2 m           26.0 s       26.5%     2.2 h      97.3 m 
INFO  22:07:26,696 ProgressMeter -   Chr3:22067157      7.9208173E7    35.8 m           27.0 s       27.0%     2.2 h      96.9 m 
INFO  22:07:56,697 ProgressMeter -   Chr3:23205729      7.9208173E7    36.3 m           27.0 s       27.3%     2.2 h      96.7 m 
INFO  22:08:26,698 ProgressMeter -   Chr3:24549660      7.9208173E7    36.8 m           27.0 s       27.7%     2.2 h      96.3 m 
INFO  22:08:56,699 ProgressMeter -   Chr3:26438887      7.9208173E7    37.3 m           28.0 s       28.2%     2.2 h      95.2 m 
INFO  22:09:26,700 ProgressMeter -   Chr3:27807101      7.9208173E7    37.8 m           28.0 s       28.5%     2.2 h      94.8 m 
INFO  22:09:56,701 ProgressMeter -   Chr3:29215342      7.9208173E7    38.3 m           29.0 s       28.9%     2.2 h      94.3 m 
INFO  22:10:26,704 ProgressMeter -   Chr3:30719994      7.9208173E7    38.8 m           29.0 s       29.3%     2.2 h      93.7 m 
INFO  22:10:56,705 ProgressMeter -   Chr3:32202526      7.9208173E7    39.3 m           29.0 s       29.7%     2.2 h      93.1 m 
INFO  22:11:26,706 ProgressMeter -   Chr3:33684710      7.9208173E7    39.8 m           30.0 s       30.1%     2.2 h      92.5 m 
INFO  22:11:56,709 ProgressMeter -   Chr3:35115506      7.9208173E7    40.3 m           30.0 s       30.5%     2.2 h      92.0 m 
INFO  22:12:26,710 ProgressMeter -     Chr4:166921     1.15621992E8    40.8 m           21.0 s       30.9%     2.2 h      91.4 m 
INFO  22:13:06,711 ProgressMeter -    Chr4:1833579     1.15621992E8    41.5 m           21.0 s       31.3%     2.2 h      91.0 m 
INFO  22:13:46,712 ProgressMeter -    Chr4:3566518     1.15621992E8    42.2 m           21.0 s       31.8%     2.2 h      90.5 m 
INFO  22:14:16,713 ProgressMeter -    Chr4:4942199     1.15621992E8    42.7 m           22.0 s       32.1%     2.2 h      90.1 m 
INFO  22:14:46,714 ProgressMeter -    Chr4:6041545     1.15621992E8    43.2 m           22.0 s       32.4%     2.2 h      89.9 m 
INFO  22:15:16,715 ProgressMeter -    Chr4:7513669     1.15621992E8    43.7 m           22.0 s       32.8%     2.2 h      89.4 m 
INFO  22:15:46,716 ProgressMeter -    Chr4:9046545     1.15621992E8    44.2 m           22.0 s       33.2%     2.2 h      88.7 m 
INFO  22:16:16,717 ProgressMeter -   Chr4:10735940     1.15621992E8    44.7 m           23.0 s       33.7%     2.2 h      87.9 m 
INFO  22:16:46,718 ProgressMeter -   Chr4:11860130     1.15621992E8    45.2 m           23.0 s       34.0%     2.2 h      87.7 m 
INFO  22:17:16,719 ProgressMeter -   Chr4:13386687     1.15621992E8    45.7 m           23.0 s       34.4%     2.2 h      87.1 m 
INFO  22:17:46,720 ProgressMeter -   Chr4:15194631     1.15621992E8    46.2 m           23.0 s       34.9%     2.2 h      86.2 m 
INFO  22:18:16,721 ProgressMeter -   Chr4:17253676     1.15621992E8    46.7 m           24.0 s       35.4%     2.2 h      85.1 m 
INFO  22:18:46,722 ProgressMeter -   Chr4:19401692     1.15621992E8    47.2 m           24.0 s       36.0%     2.2 h      83.9 m 
INFO  22:19:16,723 ProgressMeter -   Chr4:20821031     1.15621992E8    47.7 m           24.0 s       36.4%     2.2 h      83.4 m 
INFO  22:19:46,724 ProgressMeter -   Chr4:22472010     1.15621992E8    48.2 m           24.0 s       36.8%     2.2 h      82.7 m 
INFO  22:20:16,725 ProgressMeter -   Chr4:23966570     1.15621992E8    48.7 m           25.0 s       37.2%     2.2 h      82.1 m 
INFO  22:20:46,726 ProgressMeter -   Chr4:25430466     1.15621992E8    49.2 m           25.0 s       37.6%     2.2 h      81.6 m 
INFO  22:21:26,727 ProgressMeter -   Chr4:27660722     1.15621992E8    49.8 m           25.0 s       38.2%     2.2 h      80.6 m 
INFO  22:21:56,728 ProgressMeter -   Chr4:29391384     1.15621992E8    50.3 m           26.0 s       38.7%     2.2 h      79.9 m 
INFO  22:22:36,729 ProgressMeter -   Chr4:31524293     1.15621992E8    51.0 m           26.0 s       39.2%     2.2 h      79.0 m 
INFO  22:23:06,730 ProgressMeter -   Chr4:33345461     1.15621992E8    51.5 m           26.0 s       39.7%     2.2 h      78.2 m 
INFO  22:23:46,731 ProgressMeter -     Chr5:465711     1.51124686E8    52.2 m           20.0 s       40.4%     2.2 h      76.9 m 
INFO  22:24:16,734 ProgressMeter -    Chr5:1809202     1.51124686E8    52.7 m           20.0 s       40.8%     2.2 h      76.5 m 
INFO  22:24:46,735 ProgressMeter -    Chr5:3228501     1.51124686E8    53.2 m           21.0 s       41.2%     2.2 h      76.0 m 
INFO  22:25:16,736 ProgressMeter -    Chr5:4701851     1.51124686E8    53.7 m           21.0 s       41.5%     2.2 h      75.5 m 
INFO  22:25:46,737 ProgressMeter -    Chr5:6304367     1.51124686E8    54.2 m           21.0 s       42.0%     2.2 h      74.9 m 
INFO  22:26:16,739 ProgressMeter -    Chr5:7415978     1.51124686E8    54.7 m           21.0 s       42.3%     2.2 h      74.7 m 
INFO  22:26:46,740 ProgressMeter -    Chr5:8665874     1.51124686E8    55.2 m           21.0 s       42.6%     2.2 h      74.3 m 
INFO  22:27:16,741 ProgressMeter -   Chr5:10164791     1.51124686E8    55.7 m           22.0 s       43.0%     2.2 h      73.8 m 
INFO  22:27:46,742 ProgressMeter -   Chr5:12052456     1.51124686E8    56.2 m           22.0 s       43.5%     2.2 h      72.9 m 
INFO  22:28:16,743 ProgressMeter -   Chr5:13502886     1.51124686E8    56.7 m           22.0 s       43.9%     2.2 h      72.4 m 
INFO  22:28:56,744 ProgressMeter -   Chr5:14761720     1.51124686E8    57.3 m           22.0 s       44.2%     2.2 h      72.3 m 
INFO  22:29:26,744 ProgressMeter -   Chr5:16312963     1.51124686E8    57.8 m           22.0 s       44.6%     2.2 h      71.7 m 
INFO  22:29:56,746 ProgressMeter -   Chr5:17472077     1.51124686E8    58.3 m           23.0 s       44.9%     2.2 h      71.4 m 
INFO  22:30:26,747 ProgressMeter -   Chr5:18749593     1.51124686E8    58.8 m           23.0 s       45.3%     2.2 h      71.1 m 
INFO  22:30:56,748 ProgressMeter -   Chr5:20074453     1.51124686E8    59.3 m           23.0 s       45.6%     2.2 h      70.7 m 
INFO  22:31:26,749 ProgressMeter -   Chr5:21377378     1.51124686E8    59.8 m           23.0 s       46.0%     2.2 h      70.3 m 
INFO  22:31:56,750 ProgressMeter -   Chr5:22843910     1.51124686E8    60.3 m           23.0 s       46.4%     2.2 h      69.8 m 
INFO  22:32:26,751 ProgressMeter -   Chr5:24266779     1.51124686E8    60.8 m           24.0 s       46.8%     2.2 h      69.3 m 
INFO  22:32:56,753 ProgressMeter -   Chr5:25667345     1.51124686E8    61.3 m           24.0 s       47.1%     2.2 h      68.8 m 
INFO  22:33:26,754 ProgressMeter -   Chr5:27066286     1.51124686E8    61.8 m           24.0 s       47.5%     2.2 h      68.3 m 
INFO  22:33:56,754 ProgressMeter -   Chr5:28444327     1.51124686E8    62.3 m           24.0 s       47.9%     2.2 h      67.9 m 
INFO  22:34:26,755 ProgressMeter -   Chr5:29907139     1.51124686E8    62.8 m           24.0 s       48.3%     2.2 h      67.4 m 
INFO  22:34:56,756 ProgressMeter -    Chr6:1554437      1.8108312E8    63.3 m           20.0 s       48.7%     2.2 h      66.7 m 
INFO  22:35:26,757 ProgressMeter -    Chr6:3141854      1.8108312E8    63.8 m           21.0 s       49.1%     2.2 h      66.1 m 
INFO  22:35:56,759 ProgressMeter -    Chr6:4615530      1.8108312E8    64.3 m           21.0 s       49.5%     2.2 h      65.6 m 
INFO  22:36:26,761 ProgressMeter -    Chr6:6482700      1.8108312E8    64.8 m           21.0 s       50.0%     2.2 h      64.8 m 
INFO  22:36:56,762 ProgressMeter -    Chr6:8086419      1.8108312E8    65.3 m           21.0 s       50.4%     2.2 h      64.2 m 
INFO  22:37:26,763 ProgressMeter -    Chr6:9661210      1.8108312E8    65.8 m           21.0 s       50.9%     2.2 h      63.6 m 
INFO  22:37:56,764 ProgressMeter -   Chr6:11126297      1.8108312E8    66.3 m           21.0 s       51.2%     2.2 h      63.1 m 
INFO  22:38:26,765 ProgressMeter -   Chr6:12412362      1.8108312E8    66.8 m           22.0 s       51.6%     2.2 h      62.7 m 
INFO  22:38:56,766 ProgressMeter -   Chr6:13610316      1.8108312E8    67.3 m           22.0 s       51.9%     2.2 h      62.4 m 
INFO  22:39:26,769 ProgressMeter -   Chr6:14609030      1.8108312E8    67.8 m           22.0 s       52.2%     2.2 h      62.2 m 
INFO  22:39:56,770 ProgressMeter -   Chr6:15401375      1.8108312E8    68.3 m           22.0 s       52.4%     2.2 h      62.1 m 
INFO  22:40:26,771 ProgressMeter -   Chr6:16423212      1.8108312E8    68.8 m           22.0 s       52.7%     2.2 h      61.9 m 
INFO  22:40:56,772 ProgressMeter -   Chr6:17549121      1.8108312E8    69.3 m           22.0 s       53.0%     2.2 h      61.6 m 
INFO  22:41:26,773 ProgressMeter -   Chr6:19220732      1.8108312E8    69.8 m           23.0 s       53.4%     2.2 h      60.9 m 
INFO  22:41:56,774 ProgressMeter -   Chr6:20521630      1.8108312E8    70.3 m           23.0 s       53.7%     2.2 h      60.5 m 
INFO  22:42:36,775 ProgressMeter -   Chr6:22135529      1.8108312E8    71.0 m           23.0 s       54.2%     2.2 h      60.1 m 
INFO  22:43:06,776 ProgressMeter -   Chr6:23389120      1.8108312E8    71.5 m           23.0 s       54.5%     2.2 h      59.7 m 
INFO  22:43:36,777 ProgressMeter -   Chr6:24893677      1.8108312E8    72.0 m           23.0 s       54.9%     2.2 h      59.1 m 
INFO  22:44:06,778 ProgressMeter -   Chr6:26400598      1.8108312E8    72.5 m           24.0 s       55.3%     2.2 h      58.6 m 
INFO  22:44:36,783 ProgressMeter -   Chr6:27661980      1.8108312E8    73.0 m           24.0 s       55.7%     2.2 h      58.2 m 
INFO  22:45:06,786 ProgressMeter -   Chr6:28912219      1.8108312E8    73.5 m           24.0 s       56.0%     2.2 h      57.8 m 
INFO  22:45:36,788 ProgressMeter -   Chr6:30405069      1.8108312E8    74.0 m           24.0 s       56.4%     2.2 h      57.2 m 
INFO  22:46:06,789 ProgressMeter -     Chr7:940522     2.12331907E8    74.5 m           21.0 s       56.9%     2.2 h      56.5 m 
INFO  22:46:36,790 ProgressMeter -    Chr7:2182061     2.12331907E8    75.0 m           21.0 s       57.2%     2.2 h      56.1 m 
INFO  22:47:06,791 ProgressMeter -    Chr7:4109297     2.12331907E8    75.5 m           21.0 s       57.7%     2.2 h      55.3 m 
INFO  22:47:46,792 ProgressMeter -    Chr7:6235558     2.12331907E8    76.2 m           21.0 s       58.3%     2.2 h      54.5 m 
INFO  22:48:16,793 ProgressMeter -    Chr7:7621387     2.12331907E8    76.7 m           21.0 s       58.6%     2.2 h      54.1 m 
INFO  22:48:46,794 ProgressMeter -    Chr7:8633470     2.12331907E8    77.2 m           21.0 s       58.9%     2.2 h      53.8 m 
INFO  22:49:16,795 ProgressMeter -    Chr7:9675647     2.12331907E8    77.7 m           21.0 s       59.2%     2.2 h      53.6 m 
INFO  22:49:46,796 ProgressMeter -   Chr7:11015606     2.12331907E8    78.2 m           22.0 s       59.5%     2.2 h      53.1 m 
INFO  22:50:16,797 ProgressMeter -   Chr7:11916692     2.12331907E8    78.7 m           22.0 s       59.8%     2.2 h      52.9 m 
WARN  22:50:23,344 ExactAFCalculator - this tool is currently set to genotype at most 6 alternate alleles in a given context, but the context at Chr7:12138269 has 7 alternate alleles so only the top alleles will be used; see the --max_alternate_alleles argument 
INFO  22:50:46,798 ProgressMeter -   Chr7:13369421     2.12331907E8    79.2 m           22.0 s       60.2%     2.2 h      52.4 m 
INFO  22:51:16,799 ProgressMeter -   Chr7:14929724     2.12331907E8    79.7 m           22.0 s       60.6%     2.2 h      51.8 m 
INFO  22:51:46,800 ProgressMeter -   Chr7:16075870     2.12331907E8    80.2 m           22.0 s       60.9%     2.2 h      51.5 m 
INFO  22:52:26,801 ProgressMeter -   Chr7:17956784     2.12331907E8    80.8 m           22.0 s       61.4%     2.2 h      50.8 m 
INFO  22:52:56,802 ProgressMeter -   Chr7:19545342     2.12331907E8    81.3 m           22.0 s       61.8%     2.2 h      50.2 m 
INFO  22:53:26,803 ProgressMeter -   Chr7:20959248     2.12331907E8    81.8 m           23.0 s       62.2%     2.2 h      49.7 m 
INFO  22:53:56,804 ProgressMeter -   Chr7:22050975     2.12331907E8    82.3 m           23.0 s       62.5%     2.2 h      49.4 m 
INFO  22:54:26,805 ProgressMeter -   Chr7:23476656     2.12331907E8    82.8 m           23.0 s       62.9%     2.2 h      48.9 m 
INFO  22:55:06,807 ProgressMeter -   Chr7:25286809     2.12331907E8    83.5 m           23.0 s       63.3%     2.2 h      48.3 m 
INFO  22:55:36,808 ProgressMeter -   Chr7:26770451     2.12331907E8    84.0 m           23.0 s       63.7%     2.2 h      47.8 m 
INFO  22:56:06,809 ProgressMeter -   Chr7:28661489     2.12331907E8    84.5 m           23.0 s       64.2%     2.2 h      47.0 m 
INFO  22:56:36,811 ProgressMeter -     Chr8:182079     2.42029528E8    85.0 m           21.0 s       64.6%     2.2 h      46.6 m 
INFO  22:57:06,813 ProgressMeter -    Chr8:1870539     2.42029528E8    85.5 m           21.0 s       65.0%     2.2 h      46.0 m 
INFO  22:57:36,814 ProgressMeter -    Chr8:3509170     2.42029528E8    86.0 m           21.0 s       65.5%     2.2 h      45.4 m 
INFO  22:58:06,815 ProgressMeter -    Chr8:4864961     2.42029528E8    86.5 m           21.0 s       65.8%     2.2 h      44.9 m 
INFO  22:58:36,816 ProgressMeter -    Chr8:6228431     2.42029528E8    87.0 m           21.0 s       66.2%     2.2 h      44.4 m 
INFO  22:59:06,818 ProgressMeter -    Chr8:7851045     2.42029528E8    87.5 m           21.0 s       66.6%     2.2 h      43.8 m 
INFO  22:59:46,819 ProgressMeter -    Chr8:9416016     2.42029528E8    88.2 m           21.0 s       67.0%     2.2 h      43.4 m 
INFO  23:00:16,820 ProgressMeter -   Chr8:10674322     2.42029528E8    88.7 m           21.0 s       67.4%     2.2 h      42.9 m 
INFO  23:00:46,821 ProgressMeter -   Chr8:12020969     2.42029528E8    89.2 m           22.0 s       67.7%     2.2 h      42.5 m 
INFO  23:01:16,822 ProgressMeter -   Chr8:13872270     2.42029528E8    89.7 m           22.0 s       68.2%     2.2 h      41.8 m 
INFO  23:01:46,823 ProgressMeter -   Chr8:15657053     2.42029528E8    90.2 m           22.0 s       68.7%     2.2 h      41.1 m 
INFO  23:02:16,824 ProgressMeter -   Chr8:17039913     2.42029528E8    90.7 m           22.0 s       69.1%     2.2 h      40.6 m 
INFO  23:02:46,826 ProgressMeter -   Chr8:18185441     2.42029528E8    91.2 m           22.0 s       69.4%     2.2 h      40.2 m 
INFO  23:03:16,826 ProgressMeter -   Chr8:19582994     2.42029528E8    91.7 m           22.0 s       69.7%     2.2 h      39.8 m 
INFO  23:03:46,829 ProgressMeter -   Chr8:20987288     2.42029528E8    92.2 m           22.0 s       70.1%     2.2 h      39.3 m 
INFO  23:04:16,832 ProgressMeter -   Chr8:22249311     2.42029528E8    92.7 m           22.0 s       70.5%     2.2 h      38.9 m 
INFO  23:04:46,832 ProgressMeter -   Chr8:23451331     2.42029528E8    93.2 m           23.0 s       70.8%     2.2 h      38.5 m 
INFO  23:05:16,835 ProgressMeter -   Chr8:25303854     2.42029528E8    93.7 m           23.0 s       71.3%     2.2 h      37.8 m 
INFO  23:05:46,836 ProgressMeter -   Chr8:26970650     2.42029528E8    94.2 m           23.0 s       71.7%     2.2 h      37.1 m 
INFO  23:06:16,837 ProgressMeter -     Chr9:120225      2.7047255E8    94.7 m           21.0 s       72.1%     2.2 h      36.6 m 
INFO  23:06:46,838 ProgressMeter -    Chr9:1214530      2.7047255E8    95.2 m           21.0 s       72.4%     2.2 h      36.2 m 
INFO  23:07:16,839 ProgressMeter -    Chr9:2381229      2.7047255E8    95.7 m           21.0 s       72.7%     2.2 h      35.8 m 
INFO  23:07:46,840 ProgressMeter -    Chr9:3805073      2.7047255E8    96.2 m           21.0 s       73.1%     2.2 h      35.3 m 
INFO  23:08:16,842 ProgressMeter -    Chr9:5183164      2.7047255E8    96.7 m           21.0 s       73.5%     2.2 h      34.9 m 
INFO  23:08:46,843 ProgressMeter -    Chr9:6527100      2.7047255E8    97.2 m           21.0 s       73.8%     2.2 h      34.4 m 
INFO  23:09:16,844 ProgressMeter -    Chr9:8206550      2.7047255E8    97.7 m           21.0 s       74.3%     2.2 h      33.8 m 
INFO  23:09:56,845 ProgressMeter -   Chr9:10249086      2.7047255E8    98.3 m           21.0 s       74.8%     2.2 h      33.1 m 
INFO  23:10:26,847 ProgressMeter -   Chr9:11430213      2.7047255E8    98.8 m           21.0 s       75.2%     2.2 h      32.7 m 
INFO  23:10:56,848 ProgressMeter -   Chr9:13034134      2.7047255E8    99.3 m           22.0 s       75.6%     2.2 h      32.1 m 
INFO  23:11:26,849 ProgressMeter -   Chr9:14579491      2.7047255E8    99.8 m           22.0 s       76.0%     2.2 h      31.5 m 
INFO  23:11:56,850 ProgressMeter -   Chr9:15877584      2.7047255E8   100.3 m           22.0 s       76.3%     2.2 h      31.1 m 
INFO  23:12:26,852 ProgressMeter -   Chr9:17234043      2.7047255E8   100.8 m           22.0 s       76.7%     2.2 h      30.6 m 
INFO  23:12:56,853 ProgressMeter -   Chr9:18704701      2.7047255E8   101.3 m           22.0 s       77.1%     2.2 h      30.1 m 
INFO  23:13:36,854 ProgressMeter -   Chr9:20751615      2.7047255E8   102.0 m           22.0 s       77.6%     2.2 h      29.4 m 
INFO  23:14:06,855 ProgressMeter -   Chr9:22244023      2.7047255E8   102.5 m           22.0 s       78.0%     2.2 h      28.8 m 
INFO  23:14:36,856 ProgressMeter -    Chr10:604634      2.9348527E8   103.0 m           21.0 s       78.4%     2.2 h      28.4 m 
INFO  23:15:06,858 ProgressMeter -   Chr10:1857177      2.9348527E8   103.5 m           21.0 s       78.7%     2.2 h      27.9 m 
INFO  23:15:36,859 ProgressMeter -   Chr10:3048680      2.9348527E8   104.0 m           21.0 s       79.1%     2.2 h      27.6 m 
INFO  23:16:06,860 ProgressMeter -   Chr10:3899710      2.9348527E8   104.5 m           21.0 s       79.3%     2.2 h      27.3 m 
INFO  23:16:36,861 ProgressMeter -   Chr10:4995490      2.9348527E8   105.0 m           21.0 s       79.6%     2.2 h      27.0 m 
INFO  23:17:16,862 ProgressMeter -   Chr10:5408868      2.9348527E8   105.7 m           21.0 s       79.7%     2.2 h      26.9 m 
INFO  23:17:46,863 ProgressMeter -   Chr10:6569843      2.9348527E8   106.2 m           21.0 s       80.0%     2.2 h      26.6 m 
INFO  23:18:16,864 ProgressMeter -   Chr10:7951282      2.9348527E8   106.7 m           21.0 s       80.4%     2.2 h      26.1 m 
INFO  23:18:46,865 ProgressMeter -   Chr10:9173367      2.9348527E8   107.2 m           21.0 s       80.7%     2.2 h      25.6 m 
INFO  23:19:26,866 ProgressMeter -  Chr10:10987842      2.9348527E8   107.8 m           22.0 s       81.2%     2.2 h      25.0 m 
INFO  23:19:56,867 ProgressMeter -  Chr10:12352422      2.9348527E8   108.3 m           22.0 s       81.5%     2.2 h      24.5 m 
INFO  23:20:26,868 ProgressMeter -  Chr10:13463700      2.9348527E8   108.8 m           22.0 s       81.8%     2.2 h      24.2 m 
INFO  23:20:56,869 ProgressMeter -  Chr10:14887162      2.9348527E8   109.3 m           22.0 s       82.2%     2.2 h      23.7 m 
INFO  23:21:26,870 ProgressMeter -  Chr10:16095223      2.9348527E8   109.8 m           22.0 s       82.5%     2.2 h      23.2 m 
INFO  23:21:56,871 ProgressMeter -  Chr10:17411331      2.9348527E8   110.3 m           22.0 s       82.9%     2.2 h      22.8 m 
INFO  23:22:26,872 ProgressMeter -  Chr10:18572003      2.9348527E8   110.8 m           22.0 s       83.2%     2.2 h      22.4 m 
INFO  23:22:56,873 ProgressMeter -  Chr10:20040306      2.9348527E8   111.3 m           22.0 s       83.6%     2.2 h      21.9 m 
INFO  23:23:26,875 ProgressMeter -  Chr10:21720588      2.9348527E8   111.8 m           22.0 s       84.0%     2.2 h      21.2 m 
INFO  23:24:06,876 ProgressMeter -    Chr11:885207     3.16692557E8   112.5 m           21.0 s       84.7%     2.2 h      20.4 m 
INFO  23:24:36,877 ProgressMeter -   Chr11:2350993     3.16692557E8   113.0 m           21.0 s       85.1%     2.2 h      19.9 m 
INFO  23:25:06,882 ProgressMeter -   Chr11:3870568     3.16692557E8   113.5 m           21.0 s       85.5%     2.2 h      19.3 m 
INFO  23:25:36,885 ProgressMeter -   Chr11:5649943     3.16692557E8   114.0 m           21.0 s       85.9%     2.2 h      18.7 m 
INFO  23:26:06,887 ProgressMeter -   Chr11:7101308     3.16692557E8   114.5 m           21.0 s       86.3%     2.2 h      18.1 m 
INFO  23:26:36,888 ProgressMeter -   Chr11:8808632     3.16692557E8   115.0 m           21.0 s       86.8%     2.2 h      17.5 m 
INFO  23:27:06,889 ProgressMeter -  Chr11:10479422     3.16692557E8   115.5 m           21.0 s       87.2%     2.2 h      16.9 m 
INFO  23:27:36,890 ProgressMeter -  Chr11:11613814     3.16692557E8   116.0 m           21.0 s       87.5%     2.2 h      16.5 m 
INFO  23:28:06,891 ProgressMeter -  Chr11:13149387     3.16692557E8   116.5 m           22.0 s       87.9%     2.2 h      16.0 m 
INFO  23:28:36,893 ProgressMeter -  Chr11:14230755     3.16692557E8   117.0 m           22.0 s       88.2%     2.2 h      15.6 m 
INFO  23:29:06,894 ProgressMeter -  Chr11:15466328     3.16692557E8   117.5 m           22.0 s       88.6%     2.2 h      15.2 m 
INFO  23:29:36,895 ProgressMeter -  Chr11:16502060     3.16692557E8   118.0 m           22.0 s       88.8%     2.2 h      14.8 m 
INFO  23:30:06,896 ProgressMeter -  Chr11:17976808     3.16692557E8   118.5 m           22.0 s       89.2%     2.2 h      14.3 m 
INFO  23:30:36,897 ProgressMeter -  Chr11:19329157     3.16692557E8   119.0 m           22.0 s       89.6%     2.2 h      13.8 m 
INFO  23:31:06,898 ProgressMeter -  Chr11:21025298     3.16692557E8   119.5 m           22.0 s       90.0%     2.2 h      13.2 m 
INFO  23:31:36,900 ProgressMeter -  Chr11:22547377     3.16692557E8   120.0 m           22.0 s       90.4%     2.2 h      12.7 m 
INFO  23:32:06,901 ProgressMeter -  Chr11:24318848     3.16692557E8     2.0 h           22.0 s       90.9%     2.2 h      12.0 m 
INFO  23:32:36,902 ProgressMeter -  Chr11:25657393     3.16692557E8     2.0 h           22.0 s       91.3%     2.2 h      11.6 m 
INFO  23:33:06,903 ProgressMeter -  Chr11:26838728     3.16692557E8     2.0 h           23.0 s       91.6%     2.2 h      11.2 m 
INFO  23:33:36,904 ProgressMeter -  Chr11:27978860     3.16692557E8     2.0 h           23.0 s       91.9%     2.2 h      10.8 m 
INFO  23:34:06,905 ProgressMeter -    Chr12:410180     3.45713663E8     2.0 h           21.0 s       92.3%     2.2 h      10.3 m 
INFO  23:34:36,907 ProgressMeter -   Chr12:1798602     3.45713663E8     2.1 h           21.0 s       92.6%     2.2 h       9.8 m 
INFO  23:35:06,908 ProgressMeter -   Chr12:3474474     3.45713663E8     2.1 h           21.0 s       93.1%     2.2 h       9.2 m 
INFO  23:35:36,909 ProgressMeter -   Chr12:5130710     3.45713663E8     2.1 h           21.0 s       93.5%     2.2 h       8.6 m 
INFO  23:36:06,910 ProgressMeter -   Chr12:7104963     3.45713663E8     2.1 h           21.0 s       94.1%     2.2 h       7.9 m 
INFO  23:36:36,911 ProgressMeter -   Chr12:8950911     3.45713663E8     2.1 h           21.0 s       94.6%     2.2 h       7.2 m 
INFO  23:37:06,912 ProgressMeter -  Chr12:10321588     3.45713663E8     2.1 h           21.0 s       94.9%     2.2 h       6.7 m 
INFO  23:37:36,913 ProgressMeter -  Chr12:12096686     3.45713663E8     2.1 h           21.0 s       95.4%     2.2 h       6.1 m 
INFO  23:38:06,914 ProgressMeter -  Chr12:13657437     3.45713663E8     2.1 h           21.0 s       95.8%     2.2 h       5.5 m 
INFO  23:38:36,915 ProgressMeter -  Chr12:14686258     3.45713663E8     2.1 h           22.0 s       96.1%     2.2 h       5.2 m 
INFO  23:39:06,916 ProgressMeter -  Chr12:16145826     3.45713663E8     2.1 h           22.0 s       96.5%     2.2 h       4.7 m 
INFO  23:39:36,920 ProgressMeter -  Chr12:18121834     3.45713663E8     2.1 h           22.0 s       97.0%     2.2 h       4.0 m 
INFO  23:40:06,923 ProgressMeter -  Chr12:19611734     3.45713663E8     2.1 h           22.0 s       97.4%     2.2 h       3.4 m 
INFO  23:40:36,924 ProgressMeter -  Chr12:21666476     3.45713663E8     2.2 h           22.0 s       97.9%     2.2 h       2.7 m 
INFO  23:41:06,925 ProgressMeter -  Chr12:23724049     3.45713663E8     2.2 h           22.0 s       98.5%     2.2 h     119.0 s 
INFO  23:41:36,926 ProgressMeter -  Chr12:25464579     3.45713663E8     2.2 h           22.0 s       99.0%     2.2 h      82.0 s 
INFO  23:42:06,927 ProgressMeter -  Chr12:27023289     3.45713663E8     2.2 h           22.0 s       99.4%     2.2 h      49.0 s 
INFO  23:42:36,928 ProgressMeter -    ChrUn:124752       3.744627E8     2.2 h           20.0 s       99.9%     2.2 h      10.0 s 
Time spent in setup for JNI call : 0.776277188
Total compute time in PairHMM computeLikelihoods() : 177.83459555800002
INFO  23:42:51,401 HaplotypeCaller - Ran local assembly on 256940 active regions 
INFO  23:42:53,303 ProgressMeter -            done     3.75096285E8     2.2 h           20.0 s      100.0%     2.2 h       0.0 s 
INFO  23:42:53,303 ProgressMeter - Total runtime 7876.71 secs, 131.28 min, 2.19 hours 
INFO  23:42:53,304 MicroScheduler - 1411963 reads were filtered out during the traversal out of approximately 5550596 total reads (25.44%) 
INFO  23:42:53,304 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter 
INFO  23:42:53,304 MicroScheduler -   -> 0 reads (0.00% of total) failing DuplicateReadFilter 
INFO  23:42:53,304 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter 
INFO  23:42:53,304 MicroScheduler -   -> 1410206 reads (25.41% of total) failing HCMappingQualityFilter 
INFO  23:42:53,304 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter 
INFO  23:42:53,305 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter 
INFO  23:42:53,305 MicroScheduler -   -> 1757 reads (0.03% of total) failing NotPrimaryAlignmentFilter 
INFO  23:42:53,305 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter 
WARN  23:42:54,767 RestStorageService - Error Response: PUT '/ACpdWgkqKkMba1eaSM3odXmub2BgcDuz.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 415, x-amz-meta-md5-hash: 559be6ecaf3c47d85aa0d8ff1de62356, Content-Type: application/octet-stream, Content-MD5: VZvm7K88R9haoNj/HeYjVg==, Date: Wed, 27 Jun 2018 21:42:53 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:Gu/fdz1yrfxiaPCr6N+lNrtf2qc=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: A997F781F44D1D9E, x-amz-id-2: gSESg6Df404zm/EUdpP9EhXATdLykJ3+erSjYG7hi+KsxKSrOKAmtmlIqxc+HLWgoVUmSqPw6as=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Wed, 27 Jun 2018 22:41:44 GMT, Connection: close, Server: AmazonS3] 
WARN  23:42:55,488 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  23:42:55,491 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3529 seconds. Retrying connection. 
INFO  23:42:56,138 GATKRunReport - Uploaded run statistics report to AWS S3 
[adiouf@node19 test8_3_1_HaplotypeCaller]$ ls
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf      ini_AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf.idx
[adiouf@node19 test8_3_1_HaplotypeCaller]$ 
```