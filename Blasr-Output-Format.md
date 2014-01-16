Blasr can print alignments using the following file formats.

**(a) blasr option: -m 0**

   blasr like human-readable output with |'s connecting matched nucleotides.

**(b) blasr option: -m 1**

   Space-delimited summary of alignments containing 11 fields:

   qname tname qstrand tstrand score pctsimilarity tstart tend tlength qstart qend qlength ncells

**(c) blasr option: -m 2**

   XML format.

**(d) blasr option: -m 3**

   Vulgar format (deprecated).

**(e) blasr option: -m 4**

   Space-delimited summary of alignments containing 13 fields:

   qname tname score pctsimilarity qstrand qstart qend qseqlength tstrand tstart tend tseqlength mapqv

**(f) blasr option: -m 5**

   Space-delimited machine-parsable format containing 19 fields:

   qname qlength qstart qend qstrand tname tlength tstart tend tstrand score nummatch nummismatch numins numdel mapqv qalignedseq matchpattern talignedseq

**(g) blasr option: -sam**

   [SAM format](samtools.sourceforge.net/SAMv1.pdf). User-defined tags are:

      (1) "XS": read alignment start position without counting previous soft clips 

      (2) "XE": read alignment end position without counting previous soft clips 

      (3) "XL": aligned read length

      (4) "XQ": query sequence length

      (5) "XT": number of continues reads, always 1 for blasr

Tips:
   If blasr option -header is specified and output file format is -m 1, -m 4 or -m 5, then fields will be printed to the first line of the output file.