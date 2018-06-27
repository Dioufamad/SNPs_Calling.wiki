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
réessayons le cutadapt : 
```
cutadapt -u 9 -U 9 -b ACACTCTTTCCCTACACGACGCTCTTCCGATCT -B ACACTCTTTCCCTACACGACGCTCTTCCGATCT -O 10 -m 35 -b TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -B TCTAGCCTTCTCGCAGCACATCCCTTTCTCACA -q 30,30 -o ./test2_cutadapt/AX227_1.cleaned.fastq -p ./test2_cutadapt/AX227_2.cleaned.fastq ./FASTQ-RAW-2MOD/AX227_1.fq.gz ./FASTQ-RAW-2MOD/AX227_2.fq.gz
```
# et en résultat on a l'analyse qualité qui montre : 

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
- comprendre le stdout de la commade bwamem dans les détails et ce qu'il fait succesivement

# Post-traitement de l'alignement
# 5 - restriction des alignement aux alignement necessaires
on veut faire du snp calling alors les paires de reads proprement alignés sont ce qui est nécessaire. on ne garde que cela et on enlève les duplicats en même temps. on en profite pour avoir deja un bam

```
samtools view -b -S -h  -f 0x2 -F 0x400 -o AX227_vsMSU7_bwamem_pp_nodup.bam AX227_vsMSU7_bwamem.sam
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
voici la commande utilisée pour picardtools un outil utilisant lancé avec java, sinspirer de cela pour lancer celle de gatk RTC :
/usr/bin/java -Xmx12g -jar /usr/local/picard-tools-2.5.0/picard.jar SortSam VALIDATION_STRINGENCY=SILENT CREATE_INDEX=TRUE SORT_ORDER=coordinate INPUT=../test5_sview_pp_nodup/AX227_vsMSU7_bwamem_pp_nodup.bam OUTPUT=./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam
on deduit la commande suivante pour gatk-RTC:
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

la commande finalement fonctionnant est donc : 
```
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -fixMisencodedQuals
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
/usr/bin/java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T RealignerTargetCreator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -fixMisencodedQuals
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -fixMisencodedQuals
```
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
Le problème est ici qu'il nous faut produire un vcf avec quelques variants pour que la commande fonctionne. lancer un 1er calling et utiliser son vcf resultat est une solution. il faudra alors lancer ce 1er calling directement sans recalibrer la qualité de base calling. Dans Toggle ceci est fait (car cet recalibration est sautée parce que celà n'apporte pas beaucoup vu le temps que cla prnd).

Exemple de configuration utilisé par Togglepour le snp calling sur du paired end data 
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

### 8-3-2 variant de Recalibrage qualité : variant filtration
une des precedentes cmd était (construisons avec celle-ci) :
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T BaseRecalibrator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_recaldata.table -fixMisencodedQuals
 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T VariantFiltration -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -rf BadCigar

```
- on ajoute le -rf BadCigar car d'experience sans celui-ci cela bloque. Ceci serait du au fait que sans celui-ci les indels consecutifs sont maintenus dans les données et HC ne les supporte pas.
Rappel sur BadCigar : This read filter will filter out the following cases:

different length and cigar length
Hard/Soft clips in the middle of the cigar
starting with deletions (with or without preceding clips)
ending in deletions (with or without follow-up clips)
fully hard or soft clipped
consecutive indels in the cigar (II, DD, ID or DI)

- L'output de HC est un vcf non filtré
- le stdout de HC est : 
```
A completer
```
### 8-3-1 variant de Recalibrage qualité : HC
la dernière ligne de cmd était (contrusions avec clle-ci) :
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T BaseRecalibrator -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_recaldata.table -fixMisencodedQuals
 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_raw_snp_indels.vcf -rf BadCigar 

```
```
K
```
```
K
```
```
K
```
```
K
```
```
K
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
