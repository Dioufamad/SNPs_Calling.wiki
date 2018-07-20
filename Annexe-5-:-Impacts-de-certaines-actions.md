# Vision : 
*L'idée de cette partie est de montrer comment certaines précautions prises dans le pipeline aurait eu un impact si elles n'étaient pas prise.
- le point de comparaison est fait avec les sorties normalisées du caller et de faire vt peek.
- on normalise pour enlever tous les appels identiques mais resprésentés juste différemment dans le vcf de sortie.
- vt peek permet d'avoir un résumé assez fourni des différents types de variants (on se focalisera surtout sur observer le nombre de SNP, MNP, CLUMPED,et les taux de ts/tv)
- une possibilité sera de lancer bk et pindel sur ces sorties ou les bam ayant donnés ces sorties pour aller pécher indels et sv
- on pourrait étendre en soumettant ces sorties/bam le ayant donné aux sv callers de ma sélection
* L'objectif est de poser ce que peut se passer pour chaque action et en même temps voir ce que nos softs puisent selon le traitement des données qu'on leur fourni
# I-Problème 1 : -fix_misencoded_quality_scores ou -allowPotentiallyMisencodedQuals ou --useOriginalQualities : 
* l'option fix_misencoded_quality_scores permet de changer l'encodage en soustraiyant 31 et trvaillant avec l'ancien encodage Sanger. Si ceci n'est pas fait et que HC travaille avec l'ancien encodage et que c'est la nouvelle qui est présente, il y'aura bcp de callings ratés. voyons si ceci est le cas : comparer 2 calling non filtré (celui obtenu sans le fix et celui avec le fix).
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
- Choix des options à comparer : Nous n'avons pas encore fait de recalibrage alors on ne testera pas l'impact de -OQ car les qualités qu'il utilisera seront juste celles qui sont là. Nous utilserons -allowPotentiallyMisencodedQuals pour génerer un bam non fixed, faire un calling sur celui-ci et comparer ce vcf avec le raw vcf obtenu avec le fix
- comparaison des deux options : 
```
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T IndelRealigner -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test6_sortsam/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.bam -targetIntervals ../test8_1_RealignerTargetCreator/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed.intervals -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned_misencBQSallowed.bam -allowPotentiallyMisencodedQuals
(1 bam + 1 bai)
puis faire le calling avec HC : 
java -Xmx12g -jar /usr/local/gatk-3.3/GenomeAnalysisTK.jar -T HaplotypeCaller -R ../test8_0_REFERENCE_with_faidx/MSU7.fa -I ../test8_2_IndelRealigner/AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realigned_misencBQSallowed.bam -o ./AX227_vsMSU7_bwamem_pp_nodup_sorted_idxed_realignedbam_misencBQSallowed_raw_snp_indels.vcf -rf BadCigar -allowPotentiallyMisencodedQuals


```
- [[sdtout de HaplotypeCaller avec -allowPotentiallyMisencodedQuals (sortie 11)|Sortie 11 : sdtout de HaplotypeCaller avec -allowPotentiallyMisencodedQuals]]

- resultats de la comparaison avec le calling avec un fix : 
NB : pour comparer deux vcf souvent il est demande la version compressée gz du vcf. pour le créer, faire : 
Download & install with make the latest tabix jar at http://sourceforge.net/projects/samtools/files/tabix/.
see here for the installation help (http://iobio.io/2015/09/03/install-run-tabix/). Once you have successfully compiled Tabix (and bgzip), you can compress your vcf files with the following command:
	$ /path/to/tabix/bgzip myvcf.vcf
	$ /path/to/tabix/tabix -p vcf myvcf.vcf.gz
These two commands will create two new files: the compressed vcf (.vcf.gz) and the index (.vcf.gz.tbi). Now you are ready to run vcf.iobio or gene.iobio, selecting these two files when prompted.
The manual page for Tabix and BGZip can be found at http://samtools.sourceforge.net/tabix.shtml.
 
- mettre ici ce que l'on a appris de la comparaison entre une detection avec un fixMisencodedQuals et un allowMisencodedQuals: - [[comparasion avec un vt peek entre une detection avec un fixMisencodedQuals et un allowMisencodedQuals (sortie 12)|Sortie 12 : comparasion avec un vt peek entre une detection avec un fixMisencodedQuals et un allowMisencodedQuals]]
```
More SNPs detected (+10 000). less indels, complex variants unchanged.
Reason why : long ago, the gatk tools werent really able to use the phred64 quality format instead allowing them to substract 31 out of every quality value made the scale comes back to the one of phred33. but by doing so, lower values are considered by the tools and they off certain detections while they are still good just because of that lower value. a new option in gatk helps working with the actual phred64 and to "save" those detections. we will keep working with the allow option and the phred64 then.
Steps to update : adopter la nouvelle commande pour l'indelrealigner faites pr generer le allowedBQS et faire un HC.
```
# II - Problème 2 : selection via les sam-flags
## II-1- impact de ne pas restreindre les alignements à seulement les reads proprement alignés en pair
## II-1- impact de garder les duplicats
## III - Problème 3 : impact de ne pas faire un indelrealigner
## IV - Problème 4 : impact de ne pas nettoyer les reads avant alignement
## Problème 5 : impact de faire un UnifiedGenotyper au lieu d'un HC
l'expérience des developpers de Toggle est que qu'en 7 jours HC a tourné et la sélection des variants n'était meme pas encore faite. Et qu'à coté Unifiedgenotyper donnait en 3 jours les résultats jusqu'à finir la sélection des variants. En comparant aussi, les résultats n'étaient pas si différents en terme de gain de variants détectés avec HC au point de devoir y mettre 4 jours+ encore. d'où UG a été choisi pour ces analyses.
NB : ne pas oublier que HC fait une detection en suivant un cadre qu'il deplace et donc recorrige si certaines incohérences lui apparaissent sur un cadre ou alors cela donne naissance à de nouveau variants. Cela est utile en medecine humaine ou le moindre variant à fréquence aussi faible qu'il puisse etre peut une cible thérapeutique et donc dans ce cas HC ou des callers plus orientées low freaquencies variants vont etre demandés et les faibles différences entre sorties ne seront pas à occulter
