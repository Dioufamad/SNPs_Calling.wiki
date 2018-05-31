# Introduction
**Demande :** Si pour 15 individus un protocole de SNP calling est demandé : 

**Definition :** Les SNPs sont des variations ponctuelles au niveau génomique et menant à un variant allélique relativement important dans la population (comparé au trait de référence). La notion d fréquence est ici importante et requise pour qu'une variation soit considérée comme SNP.

**Besoin :** Dans le cadre d'analyses de diversité, nous pouvons nous poser des questions sur les variations au niveau phénotypique (ensemble des traits observables chez un individu). Or,le phénotype peut être rapporté au génotype (la séquence génétique ayant codé pour ce caractère) chez un individu. Alors, dans une population, la diversité  entre sous-groupes pour un caractère considéré peut etre mieux comprise en : 
* reçensant les genotypes présents dans cette population (genotypage)
* mettant en relation certains phénotypes à des genotypes

**Genotypage :** recençer les génotypes présents commence par reconnaitre pour un locus plusieurs configurations de la séquence à cette position. Séquencer les chantillons recoltés puis montrer sur ces séquences obtenues une différence avec une séquence de référence. L'échantillonnage doit etre représentatif de la population pour ne pas surestimer ni sous estimer la fréquence d'un variant.

# II - Données traitées
Nous choissionns de nous concentrer sur les données issues de technologies de séquençage dites de 2nd génération. 
Leurs avantages sont : 
* un débit 100 fois plus rapide que celui proposé par la Sanger sequencing
* plus rapide : sur une période de quelques, le genome de toute espèce peut être disponible
* sequencing de novo à moindre cout
* cout moindre a pour conséquence, reséquençage d'espèces connues ou d'échantillon représentation
* permet de detecter des variaions genomiqes : SNP, Indels et SV. combiné aux autres analyses omiques dans lesquelles les NGS sont utilisables (ex: metabolomique, transcriptomique etc), on a une image presque complète des états du génome 

Un point d'attention : technologie à haut débit => analyse sensible à des erreurs de la technologie
Conséquence : utiliser les donées de 2nde génération NGS pour de bons résultats dépend aussi de faire une sélection d'outils bioinformatiques fiables et adaptés.

Schéma de travail : Nous allons ici donner des outils en décrire des points de méthodologie.

# III - La detection des SNP : 
elle inclut 2 tâches : 
* alignement à un genome de reference
* la detection proprement dite des SNP
## L'alignement :
2 types d'algorythmes (:  
* ceux basés sur le tri des suffixes : avantage = memory-efficient et plus rapide ; inconvenient = moins précis
* ceux basés sur les tables de hashage : avantage = plus sensiblle; Inconvenient = plus lent
## La detection proprement die des SNP
elle est faite par des SNP ou genotype callers.2 types: 
* ceux utilisant une approche heuristique
* ceux utilisant une approche probabiliste


2 Pipelines sont rapportés par Ricke et al., 2018 : un de SAMools et un autre de GATK.
# II - Pipeline SAMtools 
## BWA MEM v0.7.12 (1) 
aligner chaque individu à la référence en alignan les reads de son séquençage à celle-ci
## SAMtools fixmate v1.3 (2)
convertir un fichier de sortie SAM en BAM
## SAMtools sort v1.3
ordonner les fichiers BAM suivant les coordonnées
## SAMtools Index v1.3 
recréer un index au fichier BAM ordonné
## Produire les detections de variants
### SAMtools v1.3 est utilisé. Ceci est fait par SAMtools mpileup. 
L'input de SAMtool mpileup est un fichir de position créé et qui contient les chromosomes concernés et la position de chaque SNP.
L'output de SAMtools mpileup : un fichier BCF (binary call format) qui contient les informations des variants sous format binaire.
### Conversion du BCF en VCF
SAMtools calls (v1.3) est utilisé pour parser le BCF et faire la conversion en VCF.
# III - Pipeline GATK
## BWA MEM v0.7.12  (1)
aligner chaque individu à la référence en alignan les reads de son séquençage à celle-ci
## SAMtools fixmate v1.3 (2)
convertir un fichier de sortie SAM en BAM
## SAMtools sort v1.3 (2)
créer un fichier ndx pour ls fichiers odonnées
## Produire les detections de variants par GATK (6,7) Haplotype Caller (v3.5)
###  BCFtools est utilisé en 1ère étape : 
output : un fichier VCF prduit à partir d'une liste de loci rsids
En absence de rsid, les loci sont ajoutés manulmmenent
### GATK HaplotypeCAler 
il n'appelle de variants que pour les loci dans le VCF d'entrée

# Exploitation de réultats 
Dans les cas des pipeline 1 SAMtools comme celui GATK, un parseur peut être construit pur renvoyer : 
* la profondeur d couverture total
* les variatnts detectés (allèles)
* le nombre de fois qu'un qu'un locus est présent sur un brin 

# Comparaison de pipelines

* Les runtimes des pipelines SAMtools et GATk sont comparées par Ricke et al., 2018 à un 3ème outil : SAMtools 7x plus rapide que GATK sous une puissance de calcul identique (3 threads) .
* GATK a arrété son support pour les plateformes Ion Torrent.
* Le pipeline SAMtools a de bonnes performances pour tous les SNP autosomaux. Cependant dans le cas où l'on aligne des reads de génomes humaines à leur référence, ~50% des SNP du chr Y sont alignés au chr X pour ce qui est de la région pseudoautosomale (PAR).


 # Bibliographie : 
(1) Li H, Durbin R. Fast and accurate short read alignment with Burrows- Wheeler transform. Bioinformatics 2009;25(14):1754–60.
(2) Li H, Handsaker B, Wysoker A, Fennell T, Ruan J, Homer N, et al. The Sequence Alignment/Map format and SAMtools. Bioinformatics 2009;25 (16):2078–9.
