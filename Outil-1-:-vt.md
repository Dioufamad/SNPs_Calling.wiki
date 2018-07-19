pour : classer et sortir les variants
- Views a VCF or VCF.GZ or BCF file. : 
```
  #views mills.bcf and outputs to standard out
  vt view -h mills.bcf
```
```
usage : vt view [options] <in.vcf>
```
```
 options : -o  output VCF/VCF.GZ/BCF file [-]
           -f  filter expression []
           -w  local sorting window size [0]
           -s  print site information only without genotypes [false]
           -H  print header only, this option is honored only for STDOUT [false]
           -h  omit header, this option is honored only for STDOUT [false]
           -p  print options and summary []
           -r  right window size for overlap []
           -l  left window size for overlap []
           -c  compression level 0-9, 0 and -1 denotes uncompressed with the former being wrapped in bgzf. [6]. try 4 because ideal in time and size
           -t  bed file for variant selection via streaming []
           -I  file containing list of intervals []
           -i  intervals []
           -?  displays help
```
- comprendre une sortie vt peek [[exemple de sortie vt peek (sortie 13)|Sortie 13 : exemple de sortie vt peek]]