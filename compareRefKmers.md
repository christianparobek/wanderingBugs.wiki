Andrew has a tool [`fa2bwt.py`](https://github.com/andrewparkermorgan/snoop/blob/master/scripts/fa2bwt.py) that is supposed to make a msBWT from a fasta file (for example a reference genome). But sadly it doesn't work. So Andrew recommended converting fastq to fastq, then running `msbwt cffq`.

First, download [`fastq_to_fastq.pl`](https://code.google.com/p/fasta-to-fastq/). Run this command on each of the reference genomes:

    perl fasta_to_fastq.pl reads.fasta > my_converted_fasta.fq

