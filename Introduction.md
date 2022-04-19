Viruses and their hosts have been engaged in an evolutionary arms race for survival likely since the inception of life on this planet. This has led to the evolution of a diverse and enigmatic array of antiviral defence mechanisms, of which many remain unknown or poorly characterised to this day. These defence mechanisms are encoded as genes in the DNA of prokaryotic (Bacteria and Archea) hosts, producing proteins with a diverse set of functions that are able to confer protection from viral invasion through a [plethora of mechanisms](https://pbs.twimg.com/media/FKwXJKaXEAEJ0XC?format=jpg&name=large). 

For the purposes of this project, the nature of these mechanisms are broadly unimportant, with the above link merely illustrative as opposed to informative; however, at times when a greater understanding of the mechanisms of these defences is necessary additional information will be provided appropriately.

Just as the prokaryotic hosts have continued to evolve new defences, we are just beginning to scratch the surface of how their viral predators may effectively and efficiently foil these systems to permit successful invasion of the host cell. Just as prokaryotic hosts encode defence systems in their genomes, their viral predators encode small proteins that act as 'defence inhibitors' in their own genomes, specifically targeting and deactivating these systems.

The aim of this project is to gain a more comprehensive understanding of how known defence inhibitor genes group and cluster together within the genomes of prokaryotic viruses (bacteriophages and conjugative plasmids), and use this understanding as a means to identify novel defence inhibitors and novel clusters of defence inhibitors within the genomes of bacteriophages and conjugative plasmids.

----
# What is going on here?

To gain an understanding of the interactions we will be studying, it is best to first look at who the key players are in this arms race. When we look at the three domains of the [tree of life](https://gyazo.com/bf740c68af259e4851fd2e36fd892fef), we see that there is a clear division between simple and complex life where the eukaryotic organisms (e.g plants, fungi, humans) divide from the prokaryotic organisms (e.g Bacteria and Archea). Whilst the difference between Bacteria and Archea is an important scientific distinction (especially considering that eukaryotes arose from within Archea), when we look at the immune systems of Bacteria, Archea and Eukaryotes, the immune systems of Bacteria and Archea are 'mostly similar' and when we look at the predators of these systems we see again more similarities than differences. Therefore, when we consider the 'host genomes' that encode immune defences it is the genomes of these organisms that we are referring to.

In comparison, the predators of these systems are a diverse bunch that fall broadly under the term 'Mobile Genetic Elements' or MGEs. These are:
Bacteriophages, Conjugative Plasmids and Transposons. 

Bacteriophages (or phages) are what we can consider a typical 'virus' in the sense that they can infect a cell, replicate within the cell and then escape from the cell to infect the rest of the surrounding prokaryotes. An important point to remember when thinking about phages is that they can merge their DNA into the genomes of their hosts, meaning many genomes of many prokaryotes that have been sequenced actually contain phages, these phages are termed 'integrated prophages' or simply prophages. 

Conjugative plasmids are small rings of DNA that the hosts treats as a 'chromosome'. They replicate within the host and are passed onto the host's offspring upon cell division. They encode genes to make something called a 'pilus' which is essentially (a long rod the bacteria sticks into other bacteria)[https://gyazo.com/4a0fa2bd00befecc0dc1009934d7c140], through which copies of the conjugative plasmid can be injected to spread the plasmid further. It is speculated that Jack's penis evolved from these microscopic sex organs. This act of moving a plasmid over to another bacteria through a pilus is called conjugation, hence conjugative plasmid.

Transposons are genes that encode machinery that replicates the gene itself, allowing it to spread to other locations in the host's genome, onto plasmids or even phage genomes that might have infected the cell. These charismatic little guys are cool and nicknamed jumping genes, but for the purposes of this project pretty much completely irrelevant so we wont talk about them any further.

In conclusion, we are looking at prokaryotes being attacked by phages and conjugative plasmids. The prokaryotes are encoding immune systems in their genomes whilst the phages and conjugative plasmids are encoding defence inhibitors.

# But what is really going on here?

Now we know who the big players in this conflict are, it is probably best we go back to the basics of biology to build up a more complete understanding of what these genomes look like and how we might go about identifying these genes.

For this I will refer you to Khan academy:
https://www.khanacademy.org/science/biology/macromolecules/nucleic-acids/v/dna-deoxyribonucleic-acid

It is important to note that when we are considering prokaryotes, they typically have only 1 circular chromosome in the region of 5 million base pairs, less complex than his example of the human genome.

https://www.khanacademy.org/science/biology/macromolecules/nucleic-acids/v/rna-transcription-and-translation

This video is useful for gaining an understanding of what exactly a gene might be. It also goes into detail on the process of 'transcription' and 'translation', whilst this is fundamental biology understanding it is not necessary for this project. Understanding that information in DNA is used to generate proteins IS important, and understanding the role of RNA as an intermediary in this process can be useful to get a grasp on how this occurs.

https://www.khanacademy.org/science/biology/macromolecules/nucleic-acids/v/molecular-structure-of-dna

The only important take away from this video is the difference between 5 prime (5") and 3 prime (3") ends of DNA and how this provides directionality when reading DNA. When reading DNA sequences they will always go from 5" -> 3" when reading from left to right. This is reiterated in more detail in the following video, providing a full explanation of this directionality:

https://www.khanacademy.org/science/biology/macromolecules/nucleic-acids/v/antiparallel-structure-of-dna-strands

After this video, the final video in the series on the structure of RNA is not important to this project and can be ignored.

Moving onto a new video series from Khan academy, we can see gain an understanding of the nature of proteins. The following is the lesson's introduction:

https://www.khanacademy.org/science/biology/macromolecules/proteins-and-amino-acids/v/introduction-to-amino-acids

The actual structure of these molecules doesn't really matter, but the central dogma that is reiterated at the start is important, as is an appreciation of how amino acid R groups contribute to protein function.

Further on in this series, it is useful to watch the video on protein structure:

https://www.khanacademy.org/science/biology/macromolecules/proteins-and-amino-acids/v/overview-of-protein-structure

The nature of these interactions doesn't matter, what matters from this video is an appreciation of how simple amino acid structures yield functionality from the aggregation of their characteristics such as electric charge, hydrophobicity and acidity etc. This is reiterated and reinforced in the subsequent video:

https://www.khanacademy.org/science/biology/macromolecules/proteins-and-amino-acids/v/tertiary-structure-of-proteins

Again the specifics of interactions in that video are not important.

With a more thorough understanding of what a protein is and where it comes from, we can look into [how genes slot into a DNA strand](https://gyazo.com/ccaaca580d3526becb5b0c9097cf143c). 

The above diagram includes many new concepts that I will cover one by one.

Firstly is the idea of a promoter. A promoter is a region of DNA that is recognised by proteins in the cell that make up the 'transcription machinery', it is essentially a big flag in the genome saying LOOK HERE ARE SOME PROTEINS WE CAN MAKE, START MAKING mRNA FOR THEM.

What follows is the operator. An operator is a region of DNA where proteins can bind to help recruit that transcription machinery or prevent it binding as a way to augment the amount of mRNA and therefore protein produced. They are not relevant to this project. The proteins that bind are the 'regulatory genes' found to the left of the operon in the diagram, by extension these aren't relevant.

The operon is a more fundamental concept that I think is important to understand for this project. It is essentially a set of genes that are all transcribed from the same operon into the same piece of messenger RNA (mRNA), from which their proteins are derived separately. 

To understand how the cell knows from this mRNA how to make each individual protein, we need to look at the [genetic code](https://gyazo.com/f9dd1c9d619f5c8cb56abaa33da05889). As touched on in the khan academy video, three letters un a row code for a single amino acid. Arguably the most important of these three letters is the sequence ATG, which codes for the amino acid methionine. Alongside being the only codon encoding methionine, it is also called the START codon as this is where the protein production machinery of the cell knows to start making a protein form. In the same vein, there are a series of STOP codons that the cell uses to stop making a protein. A single mRNA may therefore have a START codon, then a STOP, then a START for a new protein and so on. A single operon can encode several genes. This allows for these genes to be regulated together by sharing an operator, allowing for their expression at the same time in response to a single stimulus. This idea of genes clustering under an operon together is one of the fundamental concepts we will exploit for gene discovery in this project.

# But why cluster?

As previously described, functionally related genes often cluster into operons. This has the benefit of simplifying the regulation of their expression by expressing them as a group, but it has a second benefit in a process called horizontal gene transfer (HGT).

We are all familiar with the idea of 'vertical gene transfer', even if we do not know it by name. This is when your genes are passed 'down' to your offspring when you reproduce, in prokaryotes this is when they replicate their genome and divide. Horizontal gene transfer would be the equivalent of me giving the gene for blue eyes to Jack and him giving me the gene for black hair. We obviously can't do this, but prokaryotes can. This process of [horizontal gene transfer](https://gyazo.com/79fbf6f3ac32cc6c98052a40937ba674) sees sections of DNA move between prokaryotes dynamically. Because of this, it is best to consider the genome of a population as something in a constant state of flux, and the aggregate diversity of the population (the meta-genome) as something unattainable to the individual but vital to the population. We will touch on this later in the context of immune systems, but for now back to clustering.

An important fact about is that the sections of DNA that are transferred are 'contiguous', that is to say they are all next to each other. This means that it is of advantage not necessarily at the level of the cell, but at the level of the gene to 'move' to locations in the genome where genes of similar function can be found. How they move is unimportant. This is because when a gene is then transferred horizontally, it can transfer with other similar genes. In the context of defence genes this means that several entire functional immune systems can move all at once. This allows for the recipient of the horizontally transferred DNA to suddenly have a whole arsenal of defence genes at their disposal.

When looking at immune genes in particular we see this is especially common, with the genes of the immune system forming regions in the genome that we call 'defence islands'. In these defence islands we see genes of the same immune system together in a single operon, but also multiple operons together making up the defence island.

A recent paper by [Sorek et al (2018)](https://sci-hub.yncjkj.com/10.1126/science.aar4120) exploited this clustering of immune systems within the genome to facilitate the discovery of a massive swathe of previously unknown systems. In the discovery of viral 'defence inhibitors' we will take a similar approach.

Just as how we see defence genes cluster together, we see the same thing happen with defence inhibitors, forming what I am calling 'defence inhibitor islands'. Examples of these appear twice in cited literature: [1](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8708921/#:~:text=Although%20some%20establishment%20genes%20are,only%20in%20the%20recipient%20cell.) [2](https://www.nature.com/articles/s41467-020-19415-3). It is most strikingly seen in the latter of these papers in [figure 6A](https://gyazo.com/13263068fc10ce38793ebeb610c0af06), here, within a 15 kilobase stretch of DNA (15,000 nucleotides) we see defence inhibitors targeting a host of different immune response genes. This clustering is the basis on which we will build our approach to identify novel defence inhibitors.

1. Taking a leaf out of the Sorek paper, we will first build a dataset of known defence inhibitors. I will assemble this together.

2. This dataset will be used to BLAST (basic local alignment search tool) a database of prokaryotic or phage genomes in search of phage that contain known defence inhibitors. BLAST is a search tool that looks in genomes for genes with the same or similar nucleotide or amino acid sequences to an input of your choice, in this case that input will be our dataset. What will be returned will be a list of all known genomes in our database of choice containing either our defence inhibitors or a closely related gene.

3. To determine how these genes cluster we will take those genomes in which two or more known genes are found and we will look at the relationship between the two genes in terms of distance and the number of genes between the two genes of interest, this will define the bounds of out search radius.

4. In those genomes in which a  one or more genes are found, for each gene found within that search radius we will make a tally of which protein family it belongs to. A protein family (pfam) is a group of closely related proteins that likely share a common function within the cell. There are databases we can use for this assignment.

5. For those pfams that commonly appear in proximity to known defence inhibitors, we will conduct BLAST searches for them in genomes with known defence inhibitors and look at how much they tend to cluster within a close proximity to our defence inhibitors. This is to eradicate from our dataset genes that frequently occur in phage genomes repeatedly as these would otherwise be false positives.

6. With our dataset now reduced to pfmas of unknown function that co-cluster in defence inhibitor islands we will take each pfam and search in prokaryotic genomes in which they are found in integrated prophages and determine the % frequency with which certain immune systems are found. if a defence inhibitor is found frequently with a certain immune system, the fact that integrated prophage carrying that gene has been able to invade prokaryotes carrying that particular immune system with high frequency is indicative of the fact that the pfam targets that immune system in particular. It is at this point that I am concerned about the breadth of pfam groups as defence inhibitors targeting multiple different immune systems may appear within a single pfam. We can mess around and optimise search radius at this point.

7. With a dataset of defence inhibitors and their likely targeted immune systems identified, the work now becomes pertinent to my own PhD. I study CRISPR/Cas immune systems in particular, which capture small sections of invading viral DNA and integrate it into their genome to use as a guide for the targeted destruction of future invading DNA. Viruses are known to inhibit this by targeting the destruction machinery, this is known, but I am after inhibitors of the first step where DNA is integrated to use as a guide. To distinguish between those that target each stage in the machinery we can seach for the propensity of these genomes containing these systems to contain self targeting spacers. I will explain this properly in due time.

----

#Our approach in more detail

To begin, we need two datasets.

The first is a dataset of known defence inhibitors, which I will assemble from the literature in a google doc.

The second is a dataset of phage genomes. Handily, [this](https://www.sciencedirect.com/science/article/pii/S0092867421000726) one is at hand and [publicly available](https://www.sanger.ac.uk/data/gut-phage-database/). This database is stored in GFF format, which is a way of storing DNA sequences and their annotations in a giant table. [Here](https://www.youtube.com/watch?v=hiRXtxcTn_I&t=931s) is an explanation of these files. 

Our data GFF files look like [this](https://gyazo.com/8ca64c8cfe22af73b387c687ab3e0fe7). The only relevant columns here are V4, V5, V7, V8 and V9.
At the bottom of the table in column 1 is the full FASTA sequence of DNA. A FASTA sequence is a DNA nucleotide sequence in the + direction of A T G and C.

Columns V4 and V5 delineate the bounds in which a coding gene (CDS) is found, V7 tells us if it is going forward on the + strand or backwards on the - strand. V8 tells us the reading frame, thankfully for this all the bounds are given in the correct reading frame. Finally V9 gives information on the protein itself, such as what it is hypothesised to do based on previous homology searches, this is useful to keep our hands on anyway.

We will need to take the coding sequences for each of these genes for each of these genomes (likely about 1,000,000 genes total) and build a database of them. This database will be used to search for our known defence inhibitors and homologous proteins [using BLAST](https://www.ncbi.nlm.nih.gov/tools/gbench/tutorial18/).

The above gyaz of an open GFF file is from one I opened in R, however if you want to handle them in python then the [package gffutils](https://pythonhosted.org/gffutils/) is likley going to prove valuable.

The file type this database will be kept as is the FASTA file format, for our purposes we would most likely want to keep the genetic content in the form of amino acid sequences as opposed to nucleotide sequences as we will want to be looking at protein homology down the line. It's here that my understanding of how we proceed becomes patchy but we can talk about it in more detail in the presentation.