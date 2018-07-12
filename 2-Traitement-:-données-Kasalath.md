# Données
- folder FAST-RAW-2MOD : contains the 20 fastq files for the 10 samples of kasalath rice
- folder FAST-RAW-MINI : contains for 3 samples, the reduced versions of their fasq files to 10 000 reads each (20000 for a samples) and we have 3 samples of those. destined to smal and fast tests.
- folder test1_fastqc : contains the results of the FASTQC tool for quality control

# 1-analyse qualité
```
fastqc FASTQ-RAW-2MOD/AX227_1.fq.gz -o test1_fastqc/
fastqc FASTQ-RAW-2MOD/AX227_2.fq.gz -o test1_fastqc/
```
result : from the sample AX227 we have 3405443 reads pairs of 83b. 
- quality score across bases is above 28 for most reads. we can strip out the reads the bases with less than 30 quality
- per base sequence sequence content is quite shaky up until the 9th base: we can trim that portion 1st-9th base. their per base gc content is also shaky maybe their trimmingwill resolve it.
# 2-trimming and low quality removing
on pense que les 9 1ères bases sont des adaptateurs. or l'otption -u/-U enlève des bases memes si leurs qualités est bonne mais qu'elle sont juste en extrmité sur la distance de trimming désignée. nous n'allons alors pas utilser d'abord cette option. essayons d'nlever les adaptateurs puis voir ce que cela donne. si il y'an encore des positions en extremité qui sont mlgré toujours "shaky" en terme de per base content, on utilisera l'option -u/-U. 
model de la ligne de commande : 
```
cutadapt -O 10 -b adapt1 -B adapt1 -m 35 -q 30,30 cutadapt_output_folder/R1_output.fq -p cutadapt_output_folder/R2_output.fq R1.fq R2.fq
```
notre vraie commande : 
```
cutadapt -b ACACTCTTTCCCTACACGACGCTCTTCCGATCT -B ACACTCTTTCCCTACACGACGCTCTTCCGATCT -O 10 -m 35 -b TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -B TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -q 30,30 -o ./test2_cutadapt/AX227_1.CUTADAPT.fastq -p ./test2_cutadapt/AX227_2.CUTADAPT.fastq ./FASTQ-RAW-2MOD/AX227_1.fq.gz ./FASTQ-RAW-2MOD/AX227_2.fq.gz
```
```
This is cutadapt 1.10 with Python 2.7.10
Command line parameters: -b ACACTCTTTCCCTACACGACGCTCTTCCGATCT -B ACACTCTTTCCCTACACGACGCTCTTCCGATCT -O 10 -m 35 -b TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -B TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -q 30,30 -o ./test2_cutadapt/AX227_1.cleaned.fastq -p ./test2_cutadapt/AX227_2.cleaned.fastq ./FASTQ-RAW-2MOD/AX227_1.fq.gz ./FASTQ-RAW-2MOD/AX227_2.fq.gz
Trimming 4 adapters with at most 10.0% errors in paired-end mode ...
Finished in 198.58 s (58 us/read; 1.03 M reads/minute).

=== Summary ===

Total read pairs processed:          3,405,443
  Read 1 with adapter:                   1,223 (0.0%)
  Read 2 with adapter:                   1,256 (0.0%)
Pairs that were too short:                   0 (0.0%)
Pairs written (passing filters):     3,405,443 (100.0%)

Total basepairs processed:   565,303,538 bp
  Read 1:   282,651,769 bp
  Read 2:   282,651,769 bp
Quality-trimmed:                       0 bp (0.0%)
  Read 1:             0 bp
  Read 2:             0 bp
Total written (filtered):    565,278,749 bp (100.0%)
  Read 1:   282,639,639 bp
  Read 2:   282,639,110 bp

=== First read: Adapter 1 ===

Sequence: ACACTCTTTCCCTACACGACGCTCTTCCGATCT; Type: variable 5'/3'; Length: 33; Trimmed: 543 times.
261 times, it overlapped the 5' end of a read
282 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	108	13.0	0	0 108
10	82	3.2	1	4 78
11	48	0.8	1	0 48
12	12	0.2	1	0 12
13	9	0.1	1	2 7
14	2	0.0	1	0 2


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	102	13.0	0	0 102
10	123	3.2	1	2 121
11	45	0.8	1	1 44
12	9	0.2	1	0 9
13	1	0.1	1	0 1
14	1	0.0	1	0 1
15	1	0.0	1	0 1

=== First read: Adapter 2 ===

Sequence: TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA; Type: variable 5'/3'; Length: 33; Trimmed: 680 times.
390 times, it overlapped the 5' end of a read
290 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	155	13.0	0	0 155
10	160	3.2	1	4 156
11	63	0.8	1	1 62
12	8	0.2	1	0 8
13	4	0.1	1	0 4


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	89	13.0	0	0 89
10	139	3.2	1	3 136
11	46	0.8	1	0 46
12	13	0.2	1	1 12
13	3	0.1	1	0 3

=== Second read: Adapter 3 ===

Sequence: ACACTCTTTCCCTACACGACGCTCTTCCGATCT; Type: variable 5'/3'; Length: 33; Trimmed: 583 times.
316 times, it overlapped the 5' end of a read
267 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	92	13.0	0	0 92
10	105	3.2	1	1 104
11	63	0.8	1	3 60
12	46	0.2	1	25 21
13	7	0.1	1	1 6
14	2	0.0	1	0 2
15	1	0.0	1	0 1


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	85	13.0	0	0 85
10	120	3.2	1	3 117
11	47	0.8	1	0 47
12	8	0.2	1	0 8
13	6	0.1	1	0 6
14	1	0.0	1	0 1

=== Second read: Adapter 4 ===

Sequence: TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA; Type: variable 5'/3'; Length: 33; Trimmed: 673 times.
399 times, it overlapped the 5' end of a read
274 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	151	13.0	0	0 151
10	158	3.2	1	2 156
11	63	0.8	1	0 63
12	16	0.2	1	1 15
13	10	0.1	1	0 10
15	1	0.0	1	0 1


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	73	13.0	0	0 73
10	128	3.2	1	1 127
11	56	0.8	1	0 56
12	11	0.2	1	0 11
13	6	0.1	1	0 6
```
faisons une analyse qualité pour voir si la qualité est acceptable maintenant
```
fastqc ./test2_cutadapt/*.fq -o test3_fastqc
```
Resultat : 
les 9 bases en 5' ayant un per base content "shaky" sont toujours là. il faut donc ajouter les options -u/ -U avec 9
NB : transfert regulier des données vers local soit pour visualisation ou backup
```
en se plaçant dans le folder adiouf_div dans le node19: 
rsync -arv ../adiouf_div bioinfo-nas.ird.fr:/home/adiouf/
puis en étant en local dans le miroir de notre dossier /home/adiouf, faire : 
rsync -arv --exclude=FASTQ-RAW-2MOD --exclude=FASTQ-RAW-MINI adiouf@bioinfo-nas.ird.fr:/home/adiouf/adiouf_div .
```
réessayons le cutadapt (placés ds l'output folder): 
```
cutadapt -u 9 -U 9 -b ACACTCTTTCCCTACACGACGCTCTTCCGATCT -B ACACTCTTTCCCTACACGACGCTCTTCCGATCT -O 10 -m 35 -b TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -B TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -q 30,30 -o ./AX227_1.cleaned.fastq -p ./AX227_2.cleaned.fastq ../FASTQ-RAW-2MOD/AX227_1.fq.gz ../FASTQ-RAW-2MOD/AX227_2.fq.gz
```
```
Trimming 4 adapters with at most 10.0% errors in paired-end mode ...
Finished in 195.98 s (60 us/read; 1.00 M reads/minute).

=== Summary ===

Total read pairs processed:          3,266,994
  Read 1 with adapter:                   1,141 (0.0%)
  Read 2 with adapter:                   1,081 (0.0%)
Pairs that were too short:                   0 (0.0%)
Pairs written (passing filters):     3,266,994 (100.0%)

Total basepairs processed:   542,321,004 bp
  Read 1:   271,160,502 bp
  Read 2:   271,160,502 bp
Quality-trimmed:                       0 bp (0.0%)
  Read 1:             0 bp
  Read 2:             0 bp
Total written (filtered):    483,492,795 bp (89.2%)
  Read 1:   241,746,133 bp
  Read 2:   241,746,662 bp

=== First read: Adapter 1 ===

Sequence: ACACTCTTTCCCTACACGACGCTCTTCCGATCT; Type: variable 5'/3'; Length: 33; Trimmed: 533 times.
253 times, it overlapped the 5' end of a read
280 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	82	12.5	0	0 82
10	100	3.1	1	4 96
11	42	0.8	1	0 42
12	23	0.2	1	1 22
13	5	0.0	1	0 5
14	1	0.0	1	0 1


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	91	12.5	0	0 91
10	137	3.1	1	3 134
11	35	0.8	1	0 35
12	14	0.2	1	0 14
13	3	0.0	1	0 3

=== First read: Adapter 2 ===

Sequence: TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA; Type: variable 5'/3'; Length: 33; Trimmed: 608 times.
333 times, it overlapped the 5' end of a read
275 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	114	12.5	0	0 114
10	131	3.1	1	4 127
11	66	0.8	1	0 66
12	15	0.2	1	1 14
13	4	0.0	1	0 4
14	2	0.0	1	0 2
15	1	0.0	1	0 1


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	88	12.5	0	0 88
10	116	3.1	1	1 115
11	55	0.8	1	1 54
12	15	0.2	1	0 15
13	1	0.0	1	0 1

=== Second read: Adapter 3 ===

Sequence: ACACTCTTTCCCTACACGACGCTCTTCCGATCT; Type: variable 5'/3'; Length: 33; Trimmed: 468 times.
216 times, it overlapped the 5' end of a read
252 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	61	12.5	0	0 61
10	90	3.1	1	4 86
11	44	0.8	1	1 43
12	19	0.2	1	0 19
13	2	0.0	1	0 2


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	84	12.5	0	0 84
10	105	3.1	1	2 103
11	43	0.8	1	1 42
12	12	0.2	1	0 12
13	3	0.0	1	0 3
14	3	0.0	1	0 3
15	1	0.0	1	0 1
17	1	0.0	1	0 1

=== Second read: Adapter 4 ===

Sequence: TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA; Type: variable 5'/3'; Length: 33; Trimmed: 613 times.
330 times, it overlapped the 5' end of a read
283 times, it overlapped the 3' end or was within the read

No. of allowed errors:
0-9 bp: 0; 10-19 bp: 1; 20-29 bp: 2; 30-33 bp: 3

Overview of removed sequences (5')
length	count	expect	max.err	error counts
9	107	12.5	0	0 107
10	135	3.1	1	6 129
11	58	0.8	1	1 57
12	22	0.2	1	0 22
13	6	0.0	1	0 6
14	2	0.0	1	0 2


Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
9	87	12.5	0	0 87
10	122	3.1	1	3 119
11	49	0.8	1	2 47
12	20	0.2	1	0 20
13	4	0.0	1	0 4
16	1	0.0	1	0 1

[adiouf@node19 test2_cutadapt]$ ls
AX227_1.cleaned.fastq  AX227_2.cleaned.fastq  BX227_1.cleaned.fastq  BX227_2.cleaned.fastq
```
# et en résultat on a l'analyse qualité (placés ds l'output folder): 
```
fastqc ../test2_cutadapt/AX227_1.cleaned.fastq -o ./
fastqc ../test2_cutadapt/AX227_2.cleaned.fastq -o ./
```
- qui montre : 
des reads entre 59/60 et 74 b. juste deux warnings (pr sequence gc content et sequence length distribution) et per base sequence content est stable maintenant. 
- pour le psGCc, c'est normal car il est assez etonnant d'avoir pile ce qu'on a en théorie. 
- et pour la sld, c'est acceptable car la taille des sequences est ici donnée pour nous informer mais on doit de toute façon utiliser cs sequences quel que soit leur taille. 



# Alignement : 
etape 1 : indexer la reference
```
copier la reference (MSU7.fa ici) dans un dossier et y faire un :
bwa index MSU7.fa
```
et on a : 
```
[adiouf@node19 test4_1_bwaindex]$ ls
MSU7.fa
[adiouf@node19 test4_1_bwaindex]$ bwa index MSU7.fa 
[bwa_index] Pack FASTA... 3.28 sec
[bwa_index] Construct BWT for the packed sequence...
[BWTIncCreate] textLength=750192570, availableWord=64786324
[BWTIncConstructFromPacked] 10 iterations done. 99581898 characters processed.
[BWTIncConstructFromPacked] 20 iterations done. 190960522 characters processed.
[BWTIncConstructFromPacked] 30 iterations done. 272174106 characters processed.
[BWTIncConstructFromPacked] 40 iterations done. 344352906 characters processed.
[BWTIncConstructFromPacked] 50 iterations done. 408501626 characters processed.
[BWTIncConstructFromPacked] 60 iterations done. 465513146 characters processed.
[BWTIncConstructFromPacked] 70 iterations done. 516181114 characters processed.
[BWTIncConstructFromPacked] 80 iterations done. 561210922 characters processed.
[BWTIncConstructFromPacked] 90 iterations done. 601229498 characters processed.
[BWTIncConstructFromPacked] 100 iterations done. 636794074 characters processed.
[BWTIncConstructFromPacked] 110 iterations done. 668399962 characters processed.
[BWTIncConstructFromPacked] 120 iterations done. 696487306 characters processed.
[BWTIncConstructFromPacked] 130 iterations done. 721447370 characters processed.
[BWTIncConstructFromPacked] 140 iterations done. 743627914 characters processed.
[bwt_gen] Finished constructing BWT in 144 iterations.
[bwa_index] 268.96 seconds elapse.
[bwa_index] Update BWT... 2.47 sec
[bwa_index] Pack forward-only FASTA... 2.04 sec
[bwa_index] Construct SA from BWT and Occ... 98.27 sec
[main] Version: 0.7.17-r1188
[main] CMD: bwa index MSU7.fa
[main] Real time: 386.277 sec; CPU: 375.032 sec
[adiouf@node19 test4_1_bwaindex]$ ls
MSU7.fa  MSU7.fa.amb  MSU7.fa.ann  MSU7.fa.bwt  MSU7.fa.pac  MSU7.fa.sa
[adiouf@node19 test4_1_bwaindex]$ 
```
5 fichiers ont été générés et constituent l'index utilisé par bwa mem pour l'alignement

Etape 2 : lancer bwa mem
```
bwa mem -t 2 -T 30 -M ../test4_1_bwaindex/MSU7.fa ../test2_cutadapt/AX227_1.cleaned.fastq ../test2_cutadapt/AX227_2.cleaned.fastq -R '@RG\tID:AX227\tSM:AX227\tPL:Illumina' > AX227_vsMSU7_bwamem.sam
```
et on a comme resultat un  fichier sam après cet affichage : 
```
[M::bwa_idx_load_from_disk] read 0 ALT contigs
[M::process] read 270286 sequences (20000131 bp)...
[M::process] read 270286 sequences (20000126 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (20, 68492, 19, 13)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (284, 847, 4476)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12860)
[M::mem_pestat] mean and std.dev: (2003.65, 2461.28)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 17052)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.54, 16.00)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (464, 2774, 4521)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12635)
[M::mem_pestat] mean and std.dev: (3096.79, 2904.05)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 16692)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (575, 2592, 6716)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 18998)
[M::mem_pestat] mean and std.dev: (3254.77, 3031.04)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 25139)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270286 reads in 89.108 CPU sec, 44.557 real sec
[M::process] read 270284 sequences (20000052 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (14, 68444, 14, 11)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (196, 562, 1283)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 3457)
[M::mem_pestat] mean and std.dev: (660.15, 597.18)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 4544)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (424, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (372, 502)
[M::mem_pestat] mean and std.dev: (440.42, 16.46)
[M::mem_pestat] low and high boundaries for proper pairs: (346, 528)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2117, 4645, 7111)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 17099)
[M::mem_pestat] mean and std.dev: (4539.00, 3153.98)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 22093)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (463, 1527, 3567)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 9775)
[M::mem_pestat] mean and std.dev: (1919.00, 1861.42)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 12879)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270286 reads in 89.273 CPU sec, 44.406 real sec
[M::process] read 270282 sequences (20000003 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (16, 68822, 14, 8)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (216, 352, 1019)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 2625)
[M::mem_pestat] mean and std.dev: (646.44, 622.12)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 3428)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.39, 16.10)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (942, 2719, 7013)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 19155)
[M::mem_pestat] mean and std.dev: (3632.07, 2905.54)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 25226)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 86.501 CPU sec, 43.013 real sec
[M::process] read 270286 sequences (20000125 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (13, 68449, 20, 7)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (310, 801, 1611)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 4213)
[M::mem_pestat] mean and std.dev: (813.00, 628.80)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 5514)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.38, 16.03)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1440, 4319, 7098)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 18414)
[M::mem_pestat] mean and std.dev: (3865.40, 2885.96)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 24072)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270282 reads in 85.831 CPU sec, 42.670 real sec
[M::process] read 270282 sequences (20000028 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (16, 68354, 12, 12)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (300, 357, 968)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 2304)
[M::mem_pestat] mean and std.dev: (350.38, 205.69)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 2972)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.54, 16.13)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2311, 5445, 8096)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 19666)
[M::mem_pestat] mean and std.dev: (4932.50, 3106.93)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 25451)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (948, 1866, 2541)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 5727)
[M::mem_pestat] mean and std.dev: (1686.91, 1035.52)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 7320)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270286 reads in 86.744 CPU sec, 43.085 real sec
[M::process] read 270284 sequences (20000142 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (22, 68692, 21, 7)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (404, 940, 6216)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 17840)
[M::mem_pestat] mean and std.dev: (2780.18, 2936.40)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 23652)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.44, 16.17)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1417, 3038, 6894)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 17848)
[M::mem_pestat] mean and std.dev: (3874.29, 2902.59)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 23325)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270282 reads in 85.959 CPU sec, 42.759 real sec
[M::process] read 270284 sequences (20000079 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (16, 68787, 19, 11)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (269, 656, 1670)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 4472)
[M::mem_pestat] mean and std.dev: (807.27, 742.90)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 5873)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.35, 16.02)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (187, 3185, 7846)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 23164)
[M::mem_pestat] mean and std.dev: (3762.74, 3382.31)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 30823)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (464, 795, 4040)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 11192)
[M::mem_pestat] mean and std.dev: (2313.91, 2405.44)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 14768)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 85.361 CPU sec, 42.432 real sec
[M::process] read 270284 sequences (20000142 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (13, 68830, 15, 7)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (87, 344, 1673)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 4845)
[M::mem_pestat] mean and std.dev: (896.38, 1132.04)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 6431)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (424, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (372, 502)
[M::mem_pestat] mean and std.dev: (440.14, 16.24)
[M::mem_pestat] low and high boundaries for proper pairs: (346, 528)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2391, 4220, 5905)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12933)
[M::mem_pestat] mean and std.dev: (4186.07, 2489.90)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 16447)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 84.324 CPU sec, 41.957 real sec
[M::process] read 270286 sequences (20000146 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (8, 68408, 17, 8)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.52, 16.03)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1403, 2630, 4619)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 11051)
[M::mem_pestat] mean and std.dev: (3205.82, 2470.98)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 14267)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 85.094 CPU sec, 42.321 real sec
[M::process] read 270284 sequences (20000097 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (18, 68584, 25, 5)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (314, 1043, 1597)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 4163)
[M::mem_pestat] mean and std.dev: (705.86, 496.73)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 5446)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.45, 16.10)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2318, 4184, 8596)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 21152)
[M::mem_pestat] mean and std.dev: (4508.84, 3254.44)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 27430)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270286 reads in 85.449 CPU sec, 42.524 real sec
[M::process] read 270284 sequences (20000003 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (12, 68628, 21, 6)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (560, 2268, 3571)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 9593)
[M::mem_pestat] mean and std.dev: (2772.58, 2711.70)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 13619)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.48, 16.15)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (409, 1708, 5211)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 14815)
[M::mem_pestat] mean and std.dev: (2766.90, 2577.98)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 19617)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 85.192 CPU sec, 42.341 real sec
[M::process] read 270286 sequences (20000081 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (14, 69001, 13, 8)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (359, 1374, 2995)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 8267)
[M::mem_pestat] mean and std.dev: (1684.93, 1596.93)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 10903)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (424, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (372, 502)
[M::mem_pestat] mean and std.dev: (440.24, 16.26)
[M::mem_pestat] low and high boundaries for proper pairs: (346, 528)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1771, 4190, 6270)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 15268)
[M::mem_pestat] mean and std.dev: (3509.00, 2129.66)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 19767)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 86.123 CPU sec, 42.824 real sec
[M::process] read 270282 sequences (20000013 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (14, 68744, 13, 11)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (329, 513, 2042)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 5468)
[M::mem_pestat] mean and std.dev: (898.67, 1218.16)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 7181)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (426, 439, 451)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (376, 501)
[M::mem_pestat] mean and std.dev: (440.58, 16.05)
[M::mem_pestat] low and high boundaries for proper pairs: (351, 526)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (3726, 4810, 6812)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12984)
[M::mem_pestat] mean and std.dev: (4824.62, 2385.87)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 16070)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (412, 758, 2094)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 5458)
[M::mem_pestat] mean and std.dev: (955.40, 862.02)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 7140)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270286 reads in 86.175 CPU sec, 42.845 real sec
[M::process] read 270284 sequences (20000099 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (17, 68690, 14, 6)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (322, 1088, 5865)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 16951)
[M::mem_pestat] mean and std.dev: (2478.24, 2902.07)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 22494)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.42, 16.05)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (47, 2722, 4810)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 14336)
[M::mem_pestat] mean and std.dev: (2874.79, 3101.04)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 19099)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270282 reads in 85.529 CPU sec, 42.571 real sec
[M::process] read 270284 sequences (20000037 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (7, 68876, 14, 9)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.30, 16.12)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (199, 3114, 4389)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12769)
[M::mem_pestat] mean and std.dev: (3162.43, 2638.96)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 16959)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 84.685 CPU sec, 42.081 real sec
[M::process] read 270284 sequences (20000017 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (13, 68746, 19, 11)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (104, 507, 4517)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 13343)
[M::mem_pestat] mean and std.dev: (2371.38, 3000.50)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 17756)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.33, 16.09)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1662, 4929, 7012)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 17712)
[M::mem_pestat] mean and std.dev: (4614.32, 3064.03)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 23062)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (617, 1229, 3192)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 8342)
[M::mem_pestat] mean and std.dev: (1623.60, 1515.09)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 10917)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 89.423 CPU sec, 44.449 real sec
[M::process] read 270284 sequences (20000110 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (8, 69211, 25, 6)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.22, 16.12)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (153, 1650, 4598)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 13488)
[M::mem_pestat] mean and std.dev: (2471.12, 2650.40)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 17933)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 87.422 CPU sec, 43.494 real sec
[M::process] read 270284 sequences (20000054 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (14, 68439, 16, 10)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (301, 374, 669)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 1405)
[M::mem_pestat] mean and std.dev: (340.73, 138.63)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 1773)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.39, 16.06)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2635, 4772, 6967)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 15631)
[M::mem_pestat] mean and std.dev: (4220.25, 2822.26)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 19963)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (479, 1224, 2899)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 7739)
[M::mem_pestat] mean and std.dev: (1144.88, 912.53)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 10159)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 87.470 CPU sec, 43.545 real sec
[M::process] read 270286 sequences (20000107 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (9, 68626, 18, 11)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.30, 16.10)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (62, 2283, 5172)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 15392)
[M::mem_pestat] mean and std.dev: (2936.56, 2942.71)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 20502)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (971, 1351, 3228)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 7742)
[M::mem_pestat] mean and std.dev: (1940.73, 1656.06)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 9999)
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 84.472 CPU sec, 42.007 real sec
[M::process] read 270284 sequences (20000147 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (15, 68824, 12, 7)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (245, 349, 4380)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12650)
[M::mem_pestat] mean and std.dev: (1658.60, 2340.53)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 16785)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.33, 16.12)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (104, 585, 6645)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 19727)
[M::mem_pestat] mean and std.dev: (2527.17, 3081.31)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 26268)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270286 reads in 81.112 CPU sec, 40.356 real sec
[M::process] read 270284 sequences (20000080 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (11, 68622, 16, 10)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (423, 574, 4272)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 11970)
[M::mem_pestat] mean and std.dev: (2097.27, 2653.87)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 15819)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (424, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (372, 502)
[M::mem_pestat] mean and std.dev: (440.04, 16.26)
[M::mem_pestat] low and high boundaries for proper pairs: (346, 528)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1838, 2787, 4810)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 10754)
[M::mem_pestat] mean and std.dev: (3095.44, 2470.34)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 13726)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (460, 926, 2367)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 6181)
[M::mem_pestat] mean and std.dev: (1272.22, 1053.51)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 8088)
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 81.245 CPU sec, 40.363 real sec
[M::process] read 270284 sequences (20000146 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (9, 68841, 15, 12)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (426, 439, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (378, 498)
[M::mem_pestat] mean and std.dev: (440.59, 15.79)
[M::mem_pestat] low and high boundaries for proper pairs: (354, 522)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (269, 697, 5115)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 14807)
[M::mem_pestat] mean and std.dev: (2332.67, 2701.96)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 19653)
[M::mem_pestat] analyzing insert size distribution for orientation RR...
[M::mem_pestat] (25, 50, 75) percentile: (426, 884, 4304)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 12060)
[M::mem_pestat] mean and std.dev: (1941.92, 2300.97)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 15938)
[M::mem_pestat] skip orientation RF
[M::mem_pestat] skip orientation RR
[M::mem_process_seqs] Processed 270284 reads in 83.597 CPU sec, 41.558 real sec
[M::process] read 270282 sequences (20000022 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (9, 68747, 22, 7)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.34, 16.07)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2105, 3119, 4217)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 8441)
[M::mem_pestat] mean and std.dev: (3056.24, 1806.26)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 10553)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 81.109 CPU sec, 40.339 real sec
[M::process] read 270284 sequences (20000072 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (10, 68676, 10, 4)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (370, 988, 3078)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 8494)
[M::mem_pestat] mean and std.dev: (1696.89, 2293.11)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 11202)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.25, 16.17)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (1803, 2306, 6457)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 15765)
[M::mem_pestat] mean and std.dev: (3415.60, 2950.24)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 20419)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270282 reads in 81.636 CPU sec, 40.614 real sec
[M::process] read 53782 sequences (3979654 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (16, 68543, 15, 7)
[M::mem_pestat] analyzing insert size distribution for orientation FF...
[M::mem_pestat] (25, 50, 75) percentile: (267, 995, 2568)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 7170)
[M::mem_pestat] mean and std.dev: (1233.14, 1528.32)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 9471)
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (425, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (375, 500)
[M::mem_pestat] mean and std.dev: (440.34, 16.04)
[M::mem_pestat] low and high boundaries for proper pairs: (350, 525)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (330, 3322, 4824)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 13812)
[M::mem_pestat] mean and std.dev: (3280.73, 3108.03)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 18306)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation FF
[M::mem_pestat] skip orientation RF
[M::mem_process_seqs] Processed 270284 reads in 82.576 CPU sec, 41.112 real sec
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (2, 13775, 8, 1)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (424, 438, 450)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (372, 502)
[M::mem_pestat] mean and std.dev: (440.38, 16.20)
[M::mem_pestat] low and high boundaries for proper pairs: (346, 528)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_process_seqs] Processed 53782 reads in 16.844 CPU sec, 8.241 real sec
[main] Version: 0.7.17-r1188
[main] CMD: bwa mem -t 2 -T 30 -M -R @RG\tID:AX227\tSM:AX227\tPL:Illumina ../test4_1_bwaindex/MSU7.fa ../test2_cutadapt/AX227_1.cleaned.fastq ../test2_cutadapt/AX227_2.cleaned.fastq
[main] Real time: 1072.196 sec; CPU: 2149.489 sec
[adiouf@node19 test4_2_bwamem]$ 
```
A revoir : 
- le nombre de threads utilisés avec -t 2 (est ce pertinent si l'on a reservé qu'un seul coeur sur le noeud
- pour travailler sur les memes données pour des SV, refaire le bwamem mais sans l'option -M sinon les régions secondaires des splitreads seront justes des alignements secondaires et non supllémentaires
- comprendre le stdout de la commande bwamem dans les détails et ce qu'il fait succesivement

# Post-traitement de l'alignement
# 5 - restriction des alignement aux alignement necessaires
on veut faire du snp calling alors les paires de reads proprement alignés sont ce qui est nécessaire. on ne garde que cela et on enlève les duplicats en même temps. on en profite pour avoir deja un bam

```
samtools view -b -S -h -f 0x2 -F 0x400 -o AX227_vsMSU7_bwamem_pp_nodup.bam ../test4_2_bwamem/AX227_vsMSU7_bwamem.sam
```
# 6 - ordonner et avoir un index en une fois
```
java jvm-args -jar picard.jar SortSam VALIDATION_STRINGENCY=SILENT CREATE_INDEX=TRUE SORT_ORDER=coordinate INPUT=output_folder/samtools_output_file.bam OUTPUT=output_folder/ptss_output_file.ba
```
ne marche pas!
commande corrigée : 
```
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam VALIDATION_STRINGENCY=SILENT CREATE_INDEX=TRUE SORT_ORDER=coordinate INPUT=../test5_sview_pp_nodup/AX227_vsMSU7_bwamem_pp_nodup.bam OUTPUT=./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam
```
commande re-corrigée (handler java raccourci) : 
```
java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam VALIDATION_STRINGENCY=SILENT CREATE_INDEX=TRUE SORT_ORDER=coordinate INPUT=../test5_sview_pp_nodup/AX227_vsMSU7_bwamem_pp_nodup.bam OUTPUT=./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam
```
- NB : -Xmx12g donne la taille maximale de memoire disponible pour la JVM. 
un fichier .bam est ordonné et un index .bai sont produits et voici le stdout : 
```
[Tue Jun 26 13:57:10 CEST 2018] picard.sam.SortSam INPUT=../test5_sview_pp_nodup/AX227_vsMSU7_bwamem_pp_nodup.bam OUTPUT=./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam SORT_ORDER=coordinate VALIDATION_STRINGENCY=SILENT CREATE_INDEX=true    VERBOSITY=INFO QUIET=false COMPRESSION_LEVEL=5 MAX_RECORDS_IN_RAM=500000 CREATE_MD5_FILE=false GA4GH_CLIENT_SECRETS=client_secrets.json
[Tue Jun 26 13:57:10 CEST 2018] Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17; Picard version: 2.5.0(2c370988aefe41f579920c8a6a678a201c5261c1_1466708365)
INFO	2018-06-26 13:57:39	SortSam	Finished reading inputs, merging and writing to output now.
[Tue Jun 26 13:58:42 CEST 2018] picard.sam.SortSam done. Elapsed time: 1,53 minutes.
Runtime.totalMemory()=2715287552
[adiouf@node19 test6_sortsam]$ 
```
- revoir la liste des outils picard tools avec `java -jar /usr/local/picard-tools-2.5.0/picard.jar -h`
- utiliser la commande de toggle pour picardtools sortsam mais reoir après dans le détail ce que c'est

# 7 - stats sur l'alignement
```
samtools flagstat ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam > AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.samtoolsFlagstat
```
le rapport généré montre :
```
5550596 + 0 in total (QC-passed reads + QC-failed reads)
3148 + 0 secondary
0 + 0 supplementary
0 + 0 duplicates
5550596 + 0 mapped (100.00% : N/A)
5547448 + 0 paired in sequencing
2773724 + 0 read1
2773724 + 0 read2
5547448 + 0 properly paired (100.00% : N/A)
5547448 + 0 with itself and mate mapped
0 + 0 singletons (0.00% : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```
# Pré-traitement au calling
- cette partie est faite avec GATK. La version 3.3 est utilisée dans toggle. Si l'on veut tout repeter avec toggle en s'assurant d juste le refaire plus rapidement de manière automatisée sans rien changer dans les output, il faudrait tester avec cette version. 
- cependant à la date actuelle du 26/06/2018, la dernière version de GA## K est la 4.0. il faudrait plus tard la comparer avec la 3.3 de toggle et savoir sur laquelle rester pour la suite.
Dans toute la suite, GATK 3.3 est utlisé.

# 8-1-RealignerTargetCreator
cherchons les intervalles nécessitant un realignement
```
- voici la commande utilisée pour picardtools un outil utilisant lancé avec java, sinspirer de cela pour lancer celle de gatk RTC :
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam VALIDATION_STRINGENCY=SILENT CREATE_INDEX=TRUE SORT_ORDER=coordinate INPUT=../test5_sview_pp_nodup/AX227_vsMSU7_bwamem_pp_nodup.bam OUTPUT=./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam
- on deduit la commande suivante pour gatk-RTC:
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals
```
NB1 : le message important dans les erreurs avec gatk est en fin de la stderror.
NB2 : Pour vérifier les options d'un outil, faire : 
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator --help
NB3 : le repertoire test8_0_REFERENCE_with_faidx contient 3 fichiers nécessaire (la reference .fa, son index .fai et un .dict et ils doivent avoir tous les 3 le meme prefixe tel que [abc.fa abc.fa.fa abc.dict]). Explication ici (https://gatkforums.broadinstitute.org/gatk/discussion/1601/how-can-i-prepare-a-fasta-file-to-use-as-reference). cette prépration de la référence est pour la suite prévu dans une partie 8-0-Préparation référence
 NB4 : cette erreur peut être rencontrée : `ERROR MESSAGE: SAM/BAM file SAMFileReader [your_bam_file] appears to be using the wrong encoding for quality scores: we encountered an extremely high quality score`. il s'agit alors du fait que la qualité des bases sont encodés dans l'ancien encodage qui est déprécié et que certains outils prennent mais que cela risque d'offset leurs calculs alors ils le signalent. L format de qualité reconnu par la specification SAM est Q0 == ASCII 33, c'est il y'a un ajout de 31 sur ce que les valeurs doivent actuellement etre. Les outils doivent soustraire alors juste 31 de chaque qualité de base et calculer avec cela. 
Pour cela il faut ajouter le flag `--fix_misencoded_quality_scores (-fixMisencodedQuals)` geeralement. l'exception est quand on doit ajouter `-allowPotentiallyMisencodedQuals`pour l'etape "PrintReads" de base recalibration (BaseRecalibrator sera fait avec "--fix_misencoded_quality_scores (-fixMisencodedQuals)")
les liens suivants sont interessants pour la question : 
(https://gatkforums.broadinstitute.org/gatk/discussion/1991/version-highlights-for-gatk-version-2-3), (https://gatkforums.broadinstitute.org/gatk/discussion/2500/depthofcoverage-producing-extremely-high-quality-score-error), (https://gatkforums.broadinstitute.org/gatk/discussion/2335/realignment-with-high-base-qualities)
- Pour les score de qualité des bases, il existe 4 encodages : 
--If the quality scores contain characters in the range ASCII 33 - 58 -> can only be Sanger
--If FastQ file is known to be from an Illumina/Solexa platform **AND** the quality scores contain characters in the range ASCII 59 - 63 -> can only be Solexa/Illumina 1.0 (can be very good score of sanger )
--If ASCII characters 64 or 65 are used in quality scores -> cannot be Illumina 1.5+
(see whole discussin on the subject here https://www.biostars.org/p/911/)
- cette image sur (https://wiki.bits.vib.be/index.php/Identify_the_Phred_scale_of_quality_scores_used_in_fastQ) resume ls diffrences entr encodages
- Trois options sont à connaitre pour faire travailler le caller avec le bon encodage de base quality : 
--fix_misencoded_quality_scores / -fixMisencodedQuals
Fix mis-encoded base quality scores
By default the GATK assumes that base quality scores start at Q0 == ASCII 33 according to the SAM specification. However, encoding in some datasets (especially older Illumina ones) starts at Q64. This argument will fix the encodings on the fly (as the data is read in) by subtracting 31 from every quality score. Note that this argument should NEVER be used by default; you should only use it when you have confirmed that the quality scores in your data are not in the correct encoding.
--allow_potentially_misencoded_quality_scores / -allowPotentiallyMisencodedQuals
Ignore warnings about base quality score encoding
This flag tells GATK to ignore warnings when encountering base qualities that are too high and that seemingly indicate a problem with the base quality encoding of the BAM or CRAM file. You should only use this if you really know what you are doing; otherwise you could seriously mess up your data and ruin your analysis.
--useOriginalQualities / -OQ
Use the base quality scores from the OQ tag
This flag tells GATK to use the original base qualities (that were in the data before BQSR/recalibration) which are stored in the OQ tag, if they are present, rather than use the post-recalibration quality scores. If no OQ tag is present for a read, the standard qual score will be used.

la commande finalement fonctionnant est donc (handler java raccourci aussi): 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -fixMisencodedQuals
```
le stdout montre ce qui suit et un fichier .intervals (chaque ligne est ChrX:posA/posA-posB) est produit: 
```
INFO  11:15:32,005 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:15:32,007 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 
INFO  11:15:32,007 HelpFormatter - Copyright (c) 2010 The Broad Institute 
INFO  11:15:32,008 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk 
INFO  11:15:32,011 HelpFormatter - Program Args: -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -fixMisencodedQuals 
INFO  11:15:32,017 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  11:15:32,017 HelpFormatter - Date/Time: 2018/06/27 11:15:32 
INFO  11:15:32,017 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:15:32,017 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:15:32,063 GenomeAnalysisEngine - Strictness is SILENT 
INFO  11:15:32,140 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 1000 
INFO  11:15:32,146 SAMDataSource$SAMReaders - Initializing SAMRecords in serial 
INFO  11:15:32,157 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.01 
INFO  11:15:32,223 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files 
INFO  11:15:32,310 GenomeAnalysisEngine - Done preparing for traversal 
INFO  11:15:32,311 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  11:15:32,311 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining 
INFO  11:15:32,311 ProgressMeter -        Location |     sites | elapsed |     sites | completed | runtime |   runtime 
INFO  11:16:02,315 ProgressMeter -    Chr2:5301633   4.8562955E7    30.0 s       0.0 s       12.9%     3.9 m       3.4 m 
INFO  11:16:32,317 ProgressMeter -   Chr3:18995357   9.8197229E7    60.0 s       0.0 s       26.2%     3.8 m       2.8 m 
INFO  11:17:02,318 ProgressMeter -    Chr5:5760985   1.5687547E8    90.0 s       0.0 s       41.8%     3.6 m       2.1 m 
INFO  11:17:32,321 ProgressMeter -   Chr6:23215145   2.04282864E8   120.0 s       0.0 s       54.5%     3.7 m     100.0 s 
INFO  11:18:02,325 ProgressMeter -    Chr8:8407193   2.5043452E8     2.5 m       0.0 s       66.8%     3.7 m      74.0 s 
INFO  11:18:32,328 ProgressMeter -  Chr10:17352357   3.10835926E8     3.0 m       0.0 s       82.9%     3.6 m      37.0 s 
INFO  11:19:02,331 ProgressMeter -  Chr12:23517641   3.69224703E8     3.5 m       0.0 s       98.4%     3.6 m       3.0 s 
INFO  11:19:06,913 ProgressMeter -            done   3.75096285E8     3.6 m       0.0 s      100.0%     3.6 m       0.0 s 
INFO  11:19:06,913 ProgressMeter - Total runtime 214.60 secs, 3.58 min, 0.06 hours 
INFO  11:19:06,916 MicroScheduler - 1162672 reads were filtered out during the traversal out of approximately 5573073 total reads (20.86%) 
INFO  11:19:06,917 MicroScheduler -   -> 0 reads (0.00% of total) failing BadCigarFilter 
INFO  11:19:06,917 MicroScheduler -   -> 406 reads (0.01% of total) failing BadMateFilter 
INFO  11:19:06,917 MicroScheduler -   -> 0 reads (0.00% of total) failing DuplicateReadFilter 
INFO  11:19:06,917 MicroScheduler -   -> 0 reads (0.00% of total) failing FailsVendorQualityCheckFilter 
INFO  11:19:06,918 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter 
INFO  11:19:06,918 MicroScheduler -   -> 0 reads (0.00% of total) failing MappingQualityUnavailableFilter 
INFO  11:19:06,918 MicroScheduler -   -> 1160521 reads (20.82% of total) failing MappingQualityZeroFilter 
INFO  11:19:06,918 MicroScheduler -   -> 1745 reads (0.03% of total) failing NotPrimaryAlignmentFilter 
INFO  11:19:06,918 MicroScheduler -   -> 0 reads (0.00% of total) failing Platform454Filter 
INFO  11:19:06,919 MicroScheduler -   -> 0 reads (0.00% of total) failing UnmappedReadFilter 
WARN  11:19:07,797 RestStorageService - Error Response: PUT '/CLi6J7GSFzGxBVGmy2CgJAG2VPFqQKr8.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 418, x-amz-meta-md5-hash: ca58fe2a019147bac1f6cd092117d90f, Content-Type: application/octet-stream, Content-MD5: ylj+KgGRR7rB9s0JIRfZDw==, Date: Wed, 27 Jun 2018 09:19:07 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:UVs6qjqcTClIHBXZLYroQKqxpIE=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: 178398585A400B3B, x-amz-id-2: LG0wfDsoWi/xgAbVs+XYhMVYd0dYj/WvROOOYGfQSvIKiptL9Q0V9jsLxntql569T7CGtXh1Uoc=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Wed, 27 Jun 2018 10:17:59 GMT, Connection: close, Server: AmazonS3] 
WARN  11:19:08,539 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  11:19:08,542 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3531 seconds. Retrying connection. 
INFO  11:19:09,088 GATKRunReport - Uploaded run statistics report to AWS S3
```
# 8-2-IndealRealigner
Realignons maintenant 
commande à rectifier : 
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -fixMisencodedQuals
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -fixMisencodedQuals
```
NB : on reconnait que si cette commande fonctionne tout vcf dans la sortie ne contient plus une information sur des indels valable et que les infos sur les indels seront à éliminer
- la commande a été allégée (/usr/bin/java devient java)
- se rappeller que l'index du bam est important ici car il est parcouru
- La sortie est un bam contenant les alignments rectifiés et son index .bai
- le stdout est : 
```
INFO  11:48:18,648 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:48:18,650 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 
INFO  11:48:18,650 HelpFormatter - Copyright (c) 2010 The Broad Institute 
INFO  11:48:18,650 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk 
INFO  11:48:18,654 HelpFormatter - Program Args: -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -fixMisencodedQuals 
INFO  11:48:18,663 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  11:48:18,663 HelpFormatter - Date/Time: 2018/06/27 11:48:18 
INFO  11:48:18,663 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:48:18,664 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:48:18,823 GenomeAnalysisEngine - Strictness is SILENT 
INFO  11:48:18,900 GenomeAnalysisEngine - Downsampling Settings: No downsampling 
INFO  11:48:18,911 SAMDataSource$SAMReaders - Initializing SAMRecords in serial 
INFO  11:48:18,923 SAMDataSource$SAMReaders - Done initializing BAM readers: total time 0.01 
INFO  11:48:19,005 GenomeAnalysisEngine - Preparing for traversal over 1 BAM files 
INFO  11:48:19,010 GenomeAnalysisEngine - Done preparing for traversal 
INFO  11:48:19,011 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  11:48:19,011 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining 
INFO  11:48:19,011 ProgressMeter -        Location |     reads | elapsed |     reads | completed | runtime |   runtime 
INFO  11:48:19,258 ReadShardBalancer$1 - Loading BAM index data 
INFO  11:48:19,259 ReadShardBalancer$1 - Done loading BAM index data 
INFO  11:48:49,232 ProgressMeter -   Chr3:20153069   1323612.0    30.0 s      22.0 s       26.5%   113.0 s      83.0 s 
INFO  11:49:19,234 ProgressMeter -   Chr6:30199454   3046364.0    60.0 s      19.0 s       56.3%   106.0 s      46.0 s 
INFO  11:49:49,235 ProgressMeter -   Chr11:2246958   4664477.0    90.0 s      19.0 s       85.0%   105.0 s      15.0 s 
INFO  11:50:05,165 ProgressMeter -            done   5550596.0   106.0 s      19.0 s      100.0%   106.0 s       0.0 s 
INFO  11:50:05,169 ProgressMeter - Total runtime 106.16 secs, 1.77 min, 0.03 hours 
INFO  11:50:05,173 MicroScheduler - 0 reads were filtered out during the traversal out of approximately 5550596 total reads (0.00%) 
INFO  11:50:05,173 MicroScheduler -   -> 0 reads (0.00% of total) failing MalformedReadFilter 
WARN  11:50:06,478 RestStorageService - Error Response: PUT '/9PBNINWa0fvLMZBWHCG5o3XeDjbsF5fD.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 413, x-amz-meta-md5-hash: b112180d4b42250c70a41841dd105fb3, Content-Type: application/octet-stream, Content-MD5: sRIYDUtCJQxwpBhB3RBfsw==, Date: Wed, 27 Jun 2018 09:50:05 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:goSgEKXZ2PbB6Y59Js5nNP77eEE=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: E4CB663BBC5693B5, x-amz-id-2: dzDVWBIHQqk1b85YzgaQH5eWzKUzYqPZLaPTRaSL+XpYWkstKTRXtiFsetTm9jCwJqNML5ruPwE=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Wed, 27 Jun 2018 10:48:57 GMT, Connection: close, Server: AmazonS3] 
WARN  11:50:07,227 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  11:50:07,233 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3530 seconds. Retrying connection. 
INFO  11:50:07,933 GATKRunReport - Uploaded run statistics report to AWS S3 
[adiouf@node19 test8_2_IndelRealigner]$ ls
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bai  AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam
[adiouf@node19 test8_2_IndelRealigner]$ 
```
Une certaine idée serait de générer un flagstat ici dans une partie 8-2-1-stats sur bam realigné. on passde dessus pour le moment car quoi que puisse etre le resultat on va travailler avec le contenu du bam realigné et ce serait juste pour voir ce qui a changé globalement dans les nombres.

# 8-3-BaseRecalibrator
Reestimer les scores de qualité d'alignement des bases
la commande précédente etait (pour rectifier depuis celle-ci et avoir la nouvelle) : 
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -fixMisencodedQuals
on a : 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T BaseRecalibrator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_recaldata.table -fixMisencodedQuals

on a l'erreur suivante : 
##### ERROR MESSAGE: Invalid command line: This calculation is critically dependent on being able to skip over known variant sites. Please provide a VCF file containing known sites of genetic variation.
```
Le problème est ici qu'il nous faut produire un vcf avec quelques variants pour que la commande fonctionne. 

When working with a non-model organism for which little or no known variant information is available the GATK developers recommend that you "bootstrap" your own list of known variants following this procedure:
```
Quote:
I'm working on a genome that doesn't really have a good SNP database yet. I'm wondering if it still makes sense to run base quality score recalibration without known SNPs.

The base quality score recalibrator treats every reference mismatch as indicative of machine error. True polymorphisms are legitimate mismatches to the reference and shouldn't be counted against the quality of a base. We use a database of known polymorphisms to skip over most polymorphic sites. Unfortunately without this information the data becomes almost completely unusable since the quality of the bases will be inferred to be much much lower than it actually is as a result of the reference-mismatching SNP sites.

However, all is not lost if you are willing to experiment a bit. You can bootstrap a database of known SNPs. Here's how it works:

• First do an initial round of SNP calling on your original, unrecalibrated data.

• Then take the SNPs that you have the highest confidence in and use that set as the database of known SNPs by feeding it as a VCF file to the base quality score recalibrator.

• Finally, do a real round of SNP calling with the recalibrated data. These steps could be repeated several times until convergence.
lancer un 1er calling et utiliser son vcf resultat est une solution. il faudra alors lancer ce 1er calling directement sans recalibrer la qualité de base calling. Dans Toggle ceci est fait (car cette recalibration est sautée parce que celà n'apporte pas beaucoup vu le temps que cla prnd) (faire une comparaison avec et sans recalibration après pour voir).
```
(http://seqanswers.com/forums/showthread.php?t=44765)

Exemple de configuration utilisé par Toggle pour le snp calling sur du paired end data 
```
#This config file is a very complete one, going from pair-end FASTQ files to a cleaned VCF, and cleaning intermediate data

$order
1=fastqc
2=cutadapt
3=bwaAln
4=bwaSampe
5=picardToolsSortSam
6=samtoolsflagstat
7=samtoolsview
8=samToolsIndex
9=gatkRealignerTargetCreator
10=gatkIndelRealigner
11=picardToolsMarkDuplicates
1000=gatkHaplotypeCaller
1001=gatkVariantFiltration
1002=gatkSelectVariants

$cleaner
3
4
9

#PUT YOUR OWN SCHEDULER CONFIGURATION HERE
#Example for SGE
#$sge
#-q YOURQUEUE.q
#-b Y

$cutadapt
-O=10
-m=35
-q=20,20
--overlap=7
# Adaptator1 is removed in the forward (-b) and reverse (-B) reads (5' and 3' position)
-b ADAPTATOR1REVERSE -B ADAPTATOR1REVERSE
# Same traitement is done for the forward adaptator sequence
-b ADAPTATOR1FORWARD -B ADAPTATOR1FORWARD

$bwa aln
-n=5

$bwa sampe
-a 500

$picardToolsSortSam
SORT_ORDER=coordinate
VALIDATION_STRINGENCY=SILENT
CREATE_INDEX=TRUE

$samToolsView
-h
-b
-f=0x02

$gatkRealignerTargetCreator
-T=RealignerTargetCreator

$gatkIndelRealigner
-T=IndelRealigner

$picardToolsMarkDuplicates
VALIDATION_STRINGENCY=SILENT
CREATE_INDEX=TRUE
REMOVE_DUPLICATES=TRUE

$gatkHaplotypeCaller
-T=HaplotypeCaller
-rf BadCigar

$gatkVariantFiltration
-T=VariantFiltration
--filterName 'FILTER-DP' --filterExpression 'DP<10 || DP>600' --filterName 'LowQual' --filterExpression 'QUAL<30'

$gatkSelectVariants
-T=SelectVariants
-selectType=SNP
```

on peut donc utiliser la detection qu'ils ont faites avec des options pas trop éloignées pour produire notre 1er vcf.

### 8-3-1 variants de Recalibrage qualité : HC
la dernière ligne de cmd était (contrusions avec clle-ci) :
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T BaseRecalibrator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_recaldata.table -fixMisencodedQuals
 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -rf BadCigar 

```
- on ajoute le -rf BadCigar car d'experience sans celui-ci cela bloque. Ceci serait du au fait que sans celui-ci les indels consecutifs sont maintenus dans les données et HC ne les supporte pas.
Rappel sur BadCigar : This read filter will filter out the following cases:

different length and cigar length
Hard/Soft clips in the middle of the cigar
starting with deletions (with or without preceding clips)
ending in deletions (with or without follow-up clips)
fully hard or soft clipped
consecutive indels in the cigar (II, DD, ID or DI)

- L'output de HC est un vcf non filtré et un .idx 
- voici la sortie stdout : 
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
### 8-3-2 variant de Recalibrage qualité : variant filtration
une des precedentes cmd était (construisons avec celle-ci) :
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T BaseRecalibrator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_recaldata.table -fixMisencodedQuals
 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T VariantFiltration -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -V ../test8_3_1_HaplotypeCaller/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf -filterName 'LowDepth' -filter 'DP<10' -filterName 'LowQual' -filter 'QUAL<30' 

```
-le stdout montre : 

```
INFO  11:02:44,218 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  11:02:44,218 HelpFormatter - Date/Time: 2018/06/28 11:02:44 
INFO  11:02:44,219 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:02:44,219 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  11:02:44,273 GenomeAnalysisEngine - Strictness is SILENT 
INFO  11:02:44,344 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 1000 
INFO  11:02:44,470 GenomeAnalysisEngine - Preparing for traversal 
INFO  11:02:44,472 GenomeAnalysisEngine - Done preparing for traversal 
INFO  11:02:44,472 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  11:02:44,472 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining 
INFO  11:02:44,472 ProgressMeter -        Location |     sites | elapsed |     sites | completed | runtime |   runtime 
INFO  11:02:57,734 ProgressMeter -            done    583200.0    13.0 s      22.0 s      100.0%    13.0 s       0.0 s 
INFO  11:02:57,735 ProgressMeter - Total runtime 13.26 secs, 0.22 min, 0.00 hours 
WARN  11:02:58,602 RestStorageService - Error Response: PUT '/liZEceyuQEHdCc3nEH5x7fvFWjwHa1hW.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 405, x-amz-meta-md5-hash: a15a41efd2317e68b717187bb3de57f4, Content-Type: application/octet-stream, Content-MD5: oVpB79Ixfmi3Fxh7s95X9A==, Date: Thu, 28 Jun 2018 09:02:57 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:BLN09DwnEdISRP5pYl1oDOpo0uI=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: 5FF7146348DFBFD5, x-amz-id-2: Ln+wAQKJItm2ny9PtedPGxDkDD24n+LMKqsQcKpBKAvfR8Tz+5y6JYcJ6H22RandpEMJOF6nqF8=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Thu, 28 Jun 2018 10:01:47 GMT, Connection: close, Server: AmazonS3] 
WARN  11:02:59,341 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  11:02:59,343 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3527 seconds. Retrying connection. 
INFO  11:02:59,923 GATKRunReport - Uploaded run statistics report to AWS S3 
[adiouf@node19 test8_3_2_VariantFiltration]$ ls
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf.idx
```
### 8-3-3 Selection du type de variants 
utiliser une anciennne commande poour batir la nouvelle : 
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T VariantFiltration -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -V ../test8_3_1_HaplotypeCaller/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf -filterName 'LowDepth' -filter 'DP<10' -filterName 'LowQual' -filter 'QUAL<30' 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T SelectVariants -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -V ../test8_3_2_VariantFiltration/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_filtered_snp_only.vcf -selectType SNP 
```
-contenu du stdout
```
INFO  14:14:41,512 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  14:14:41,514 HelpFormatter - The Genome Analysis Toolkit (GATK) v3.3-0-g37228af, Compiled 2014/10/24 01:07:22 
INFO  14:14:41,514 HelpFormatter - Copyright (c) 2010 The Broad Institute 
INFO  14:14:41,514 HelpFormatter - For support and documentation go to http://www.broadinstitute.org/gatk 
INFO  14:14:41,517 HelpFormatter - Program Args: -T SelectVariants -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -V ../test8_3_2_VariantFiltration/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels_filtered.vcf -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_filtered_snp_only.vcf -selectType SNP 
INFO  14:14:41,523 HelpFormatter - Executing as adiouf@node19.alineos.net on Linux 3.10.0-693.11.6.el7.x86_64 amd64; OpenJDK 64-Bit Server VM 1.8.0_65-b17. 
INFO  14:14:41,523 HelpFormatter - Date/Time: 2018/06/28 14:14:41 
INFO  14:14:41,523 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  14:14:41,523 HelpFormatter - -------------------------------------------------------------------------------- 
INFO  14:14:41,577 GenomeAnalysisEngine - Strictness is SILENT 
INFO  14:14:41,648 GenomeAnalysisEngine - Downsampling Settings: Method: BY_SAMPLE, Target Coverage: 1000 
INFO  14:14:41,757 GenomeAnalysisEngine - Preparing for traversal 
INFO  14:14:41,759 GenomeAnalysisEngine - Done preparing for traversal 
INFO  14:14:41,759 ProgressMeter - [INITIALIZATION COMPLETE; STARTING PROCESSING] 
INFO  14:14:41,759 ProgressMeter -                 | processed |    time |    per 1M |           |   total | remaining 
INFO  14:14:41,760 ProgressMeter -        Location |     sites | elapsed |     sites | completed | runtime |   runtime 
INFO  14:14:51,830 SelectVariants - 458840 records processed. 
INFO  14:14:53,434 ProgressMeter -            done    583200.0    11.0 s      20.0 s      100.0%    11.0 s       0.0 s 
INFO  14:14:53,435 ProgressMeter - Total runtime 11.68 secs, 0.19 min, 0.00 hours 
WARN  14:14:54,307 RestStorageService - Error Response: PUT '/1QtH5ugL2ciyULpm5DIMwyYo3aru6Th6.report.xml.gz' -- ResponseCode: 403, ResponseStatus: Forbidden, Request Headers: [Content-Length: 402, x-amz-meta-md5-hash: 0e6f8f2d5089e8e09ab2f5ce17ff05fb, Content-Type: application/octet-stream, Content-MD5: Dm+PLVCJ6OCasvXOF/8F+w==, Date: Thu, 28 Jun 2018 12:14:53 GMT, Authorization: AWS AKIAI22FBBJ37D5X62OQ:A9etMJc7DAgs1PHUQvnaMAXitHU=, User-Agent: JetS3t/0.8.1 (Linux/3.10.0-693.11.6.el7.x86_64; amd64; fr; JVM 1.8.0_65), Host: broad.gsa.gatk.run.reports.s3.amazonaws.com, Expect: 100-continue], Response Headers: [x-amz-request-id: 825D058C7990B8AF, x-amz-id-2: N1Ho7RXrXVTCN+R3CPI1SeRZkCfH+TmA7kbvDHyDNK6IPHlPiJ/+a2EeaxdmzAR1UyB4YZMEOAo=, Content-Type: application/xml, Transfer-Encoding: chunked, Date: Thu, 28 Jun 2018 13:13:41 GMT, Connection: close, Server: AmazonS3] 
WARN  14:14:55,054 HttpMethodBase - Cookie rejected: "$Version="1"; aws-priv="eyJ2IjoxLCJldSI6MSwic3QiOjB9"; $Path="/"; $Domain=".aws.amazon.com"". Illegal domain attribute ".aws.amazon.com". Domain of origin: "aws.amazon.com" 
WARN  14:14:55,056 RestStorageService - Adjusted time offset in response to RequestTimeTooSkewed error. Local machine and S3 server disagree on the time by approximately 3527 seconds. Retrying connection. 
INFO  14:14:55,615 GATKRunReport - Uploaded run statistics report to AWS S3 
[adiouf@node19 test8_3_3_SelectVariants]$ ls
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_filtered_snp_only.vcf
AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_filtered_snp_only.vcf.idx
[adiouf@node19 test8_3_3_SelectVariants]$ 

```
Pour être plus stringeant et entrainer un bon model pour le recalibrage, il faut lui fournir un vcf qui ai pas trop de snp mais qui en ai des solides aussi. on va jouer sur le DP (nbre d reads suportant un variant). 
il faudrait étudier le nbre de reads globalement sur out notre echantillon.
```
K
```
Autre problème : l'option fix_misencoded_quality_scores permet de changer l'encodage en soustraiyant 31 et trvaillant avec l'ancien encodage Sanger. Si ceci n'est pas fait et que HC travaille avec l'ancien encodage et que c'est la nouvelle qui est présente, il y'aura bcp de callings ratés. voyons si ceci est le cas : comparer 2 calling non filtré (celui obtenu sans le fix et celui avec le fix).
-Résultat : en voulant lancer la meme cmd de l'HC mais avec le fix des quality scores des bases, on a : 
`##### ERROR MESSAGE: Bad input: while fixing mis-encoded base qualities we encountered a read that was correctly encoded; we cannot handle such a mixture of reads so unfortunately the BAM must be fixed with some other tool`

- Ceci veut dire que les quality scores des bases sont deja reparées. ceci a déja été fait en effet avec l'indelrealigner. ce que l'on peut faire c'est faire un indelrealigner sans rectifier les quality scores des bases et faire un calling HC dessus et comparer. Nous avons les 3 options suivantes pour bien gérer les quelity scores et fair travailler le caller sur le bon encodage : 
`--fix_misencoded_quality_scores / -fixMisencodedQuals
Fix mis-encoded base quality scores`

`--allow_potentially_misencoded_quality_scores / -allowPotentiallyMisencodedQuals
Ignore warnings about base quality score encoding`
.
`--useOriginalQualities / -OQ
Use the base quality scores from the OQ tag`
Nous n'avons pas encore fait de recalibrage alors on ne testera pas l'impact de -OQ car les qualités qu'il utilisera seront juste celles qui sont là. Nous utilserons -allowPotentiallyMisencodedQuals pour génerer un bam non fixed, faire un calling sur celui-ci et comparer ce vcf avec le raw vcf obtenu avec le fix
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned_misencBQSallowed.bam -allowPotentiallyMisencodedQuals
(1 bam + 1 bai)
puis faire le calling avec HC : 
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned_misencBQSallowed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_misencBQSallowed_raw_snp_indels.vcf -rf BadCigar -allowPotentiallyMisencodedQuals


```
-la stdout montre : 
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
- comparaison avec le calling avec un fix : 
```
k
```
# 8-4-PrintReads
renvoyons les alignements corrigés 
```
K
```
prochaine commande : 
```
K
```
# How to evaluate the coverage to know how to restrict at a high quality of bases : (http://www.gettinggeneticsdone.com/2014/03/visualize-coverage-exome-targeted-ngs-bedtools.html)
- Evaluer la profondeur et l'uiliser pour filtrer les résukats du calling : 
http://www.gettinggeneticsdone.com/2014/03/visualize-coverage-exome-targeted-ngs-bedtools.html

# Commentaires sur le format vcf 
- les Phred-scaled quality scores : 
GATK | Doc #4260 | Phred-scaled Quality Scores (https://software.broadinstitute.org/gatk/documentation/article.php?id=4260)
- le format gGVCF vs VCF : 
(https://gatkforums.broadinstitute.org/gatk/discussion/4017/what-is-a-gvcf-and-how-is-it-different-from-a-regular-vcf) : 
* les gVCF sont des VCF qui rapportent l'information liée à chaque position de la région séquencée et étudiée (intervalle d'intéret) et cela que cette position soit variante ou pas. Ils sont similaires au VCF obtenu en utilisant l'option `--output_mode EMIT_ALL_SITES` De UnifiedGenotyper sauf qu'on utilisera HC pour les avoir. Ils sont utilisés pour les analyses de cohortes. 2 types de gVCF can be obtained with HC : 
* With BP_RESOLUTION, you get a gVCF with an individual record at every site: either a variant record, or a non-variant record. 
* With GVCF, you get a gVCF with individual variant records for variant sites, but the non-variant sites are grouped together into non-variant block records that represent intervals of sites for which the genotype quality (GQ) is within a certain range or band. The GQ ranges are defined in the ##GVCFBlock line of the gVCF header. The purpose of the blocks (also called banding) is to keep file size down, and there is no downside for the downstream analysis, so we do recommend using the -GVCF option.
- use this workflow for cohort analysis : the principle is to analyse every bams of a sample until gvcf is obtained, join all sammple's bam and obtain one bam that you filter
https://software.broadinstitute.org/gatk/documentation/article.php?id=3893


# Méthodes de représentation
## Variant normalisation and comparison
vtnormalise and vcfeval in RTG tools
- vt : (https://github.com/atks/vt) et its wiki (https://genome.sph.umich.edu/wiki/Vt) 
pour : 
*normaliser : voir les regles ici (https://genome.sph.umich.edu/wiki/Variant_Normalization)
*faire des calculs et tracés de diagramm de Venn (à voir)
- comparer vaec RTG tools (https://github.com/RealTimeGenomics/rtg-tools) : 
*
*
## Circos plots
- The genome is a large structure with localized regions of interest, frequently separated by large oceans of uninteresting sequence. To help visualize data in this context, Circos can create images with variable axis scaling, permitting local magnification of genomic regions to be controlled without cropping. Scale smoothing ensures that the magnification level changes smoothly. In combination with axis breaks and custom ideogram order, the final image can be easily tuned to offer the clearest illustration of your data.
http://circos.ca/intro/genomic_data/img/circos-conde-nast-large.png
- The graphic shows the human genome annotated with data related to genes implicated in disease, regions of variation found in various populations, and regions of similarity between chromosomes.

# Améliorations du pipeline 
- un pipeline éliminant les SNP proches car penant qu'ils sont issus de recombinaison...not understood and feared to be old resultats now outdated. to review it. (http://userweb.eng.gla.ac.uk/cosmika.goswami/snp_calling/SNPCalling.html)
