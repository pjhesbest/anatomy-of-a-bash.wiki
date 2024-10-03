
### Defining arguments

One way to achieve a multi-sample functioning script, very simply is to feed files into your script. The most basic way to do this in bash is to just add them to you line of code:

```{sh}
# write the script - assembly.sh
echo -e "#!/usr/bin/env bash
conda activate spades
spades.py -1 ${1} -2 ${2} -o ${3}
conda deactivate" > assembly.sh

# running the script
assembly.sh ${SAMPLE}_R1-fastq.gz ${SAMPLE}_R2-fastq.gz ${SAMPLE}_assembly-out
```

Your files are defined sequentially, so the first file following <code>assembly.sh</code> is \${1}, the second ${2}, so on. This is not the most usefriendly, if you are going to be sharing scripts for colleagues to use will be clunk for other to use. 

This is why its valuable to write script that have help mesages and defined flags that you can run as follows:

```{sh}
# BASH example
assembly.sh -i ${SAMPLEID}_R1-fastq.gz -r ${SAMPLEID}_R2-fastq.gz -o ${SAMPLEID}

# R example
Rscript assembly-stats.R -i ${SAMPLEID}.assembly-stats.txt -o ${SAMPLEID}.assembly-summary.csv

# Python example
python assembly-plotting.py -i ${SAMPLEID}.assembly-summary.csv -o ${SAMPLEID}.plot.png
```

First, we need to define the arguments for the script, and this is achieved using the <code>while getopts a\:b:c:h option; do</code>. Which looks worse than it actually is. This is utilising a <code>while</code> command to search for 

```{sh}
while getopts i:o:t:h option
do 
    case "${option}" in 
        i)input=${OPTARG};;
        o)output=${OPTARG};;
        t)threads=${OPTARG};;
        h)Help; exit;;
    esac
done
```

