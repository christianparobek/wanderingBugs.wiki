Use `python/2.7.1` (at least for `kmer_profile.py`).

Andrew has a tool [`fa2bwt.py`](https://github.com/andrewparkermorgan/snoop/blob/master/scripts/fa2bwt.py) that is supposed to make a msBWT from a fasta file (for example a reference genome). But sadly it doesn't work. So Andrew recommended converting fastq to fastq, then running `msbwt cffq`.

First, find the reference genomes. I'm using:

* _P. falciparum_ 3D7 v9.3
* _P. vivax_ Sal1 v10.0
* _H. sapiens_ hg19 - from KURE
* [_A. dirus_ WRAIR v2.0](https://olive.broadinstitute.org/collections/anopheles.4)
* [_P. jirovecii_](http://www.ncbi.nlm.nih.gov/Traces/wgs/?val=CAKM01#contigs) - from [Cisse 2012](http://www.ncbi.nlm.nih.gov/pubmed/23269827)
* _T. cruzi_ ????

Fortunately, these references' chromosomes are broken up into short lines of text. Using a custom `python` script ([`fastqMaker.py`](https://github.com/christianparobek/wanderingBugs/blob/master/compareRefKmers/msBWTs/ref2fastq.py)), checking that these "reads" are of equal length, padding any short reads, making the sequence characters upper case, and converting to `fastq` format.

Next, I'm using the following command to create the msBWT data structures on Kure:

    msbwt cffq genome/ genome.fq.gz -u

Next step is to use Andrew's `kmer_profile.py`. It requires several packages, including his `snoop` package and `MUSCython` (both initialized with an `__init__.py` file, as is apparently usual). Oddly enough, they're in my `~/lib/python2.7` directory, but that's not a part of my `PYTHONPATH`. Tried adding it, but no luck, so quick workaround is just putting these package dirs in same folder as `kmer_profile.py`. Now it works. Launched off a whole bunch of jobs using the [launcher.sh](https://github.com/christianparobek/wanderingBugs/blob/master/compareRefKmers/launcher.sh) script.

Once these jobs finished several days later, I need a way of filtering out all the lines with a 0 in the PCP (first) column.

    grep -v -P "\D\t0\t" * | sed 's/:/\t/' | sort -k3 -n -r > results.out
        # -P is perl regex, find lines with {non-digit}{tab}{0}{tab}
        # sed replaces a colon with a tab
        # finally, sort the results by the third column (PCP column), numerically, and in reverse order

