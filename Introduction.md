Viruses and their hosts have been engaged in an evolutionary arms race for survival likely since the inception of life on this planet. This has led to the evolution of diverse and enigmatic array of antiviral defence mechanisms, of which many remain unknown or poorly characterised to this day. These defence mechanisms are encoded as genes in the DNA of prokaryotic (Bacteria and Archea) hosts, producing proteins with a diverse set of functions that are able to confer protection from viral invasion through a [plethora of mechanisms](https://pbs.twimg.com/media/FKwXJKaXEAEJ0XC?format=jpg&name=large). 

For the purposes of this project, the nature of these mechanisms are broadly unimportant, with the above link merely illustrative as opposed to informative; however, at times when a greater understanding of the mechanisms of these defences is necessary additional information will be provided appropriately.

Just as the prokaryotic hosts have continued to evolve new defences, we are just beginning to scratch the surface of how their viral predators may effectively and efficiently foil these systems to permit successful invasion of the host cell. Just as prokaryotic hosts encode defence systems in their genomes, their viral predators encode small proteins that act as 'defence inhibitors' in their own genomes, specifically targeting and deactivating these systems.

The aim of this project is to gain a more comprehensive understanding of how known defence inhibitor genes group and cluster together within the genomes of prokaryotic viruses (bacteriophages and conjugative plasmids), and use this understanding as a means to identify novel defence inhibitors and novel clusters of defence inhibitors within the genomes of bacteriophages and conjugative plasmids.

----
# What is going on here?

To gain an understanding of the interactions we will be studying, it is best to first look at who the key players are in this arms race. When we look at the three domains of the [tree of life](https://gyazo.com/bf740c68af259e4851fd2e36fd892fef), we see that there is a clear division between simple and complex life where the eukaryotic organisms (e.g plants, fungi, humans) divide from the prokaryotic organisms (e.g Bacteria and Archea). Whilst the difference between Bacteria and Archea is an important scientific distinction (especially considering that eukaryotes arose from within Archea), when we look at the immune systems of Bacteria, Archea and Eukaryotes, the immune systems of Bacteria and Archea are 'mostly similar' and when we look at the predators of these systems we see again more similarities than differences. Therefore, when we consider the 'host genomes' that encode immune defences it is the genomes of these organisms that we are referring to.

In comparison, the predators of these systems are a diverse bunch that fall broadly under the term 'Mobile Genetic Elements' or MGEs. These are:
Bacteriophages, Conjugative Plasmids and Transposons. 

Bacteriophages (or phages) are what we can consider a typical 'virus' in the sense that they can infect a cell, replicate within the cell and then escape from the cell to infect the rest of the surrounding prokaryotes. An important point to remember when thinking about phages is that they can merge their DNA into the genomes of their hosts, meaning many genomes of many prokaryotes that have been sequenced actually contain phages, these phages are termed 'integrated prophages' or simply prophages. 

Conjugative plasmids are small rings of DNA that the hosts treats as a 'chromosome'. They replicate within the host and are passed onto the host's offspring upon cell division. They encode genes to make something called a 'pilus' which is essentially (a long rod the bacteria sticks into other bacteria)[https://gyazo.com/4a0fa2bd00befecc0dc1009934d7c140], through which copies of the conjugative plasmid can be injected to spread the plasmid further. It is speculated that Jack's penis evolved from these microscopic sex organs.

Transposons are genes that encode machinery that replicates the gene itself, allowing it to spread to other locations in the host's genome, onto plasmids or even phage genomes that might have infected the cell. These charismatic little guys are cool, but for the purposes of this project pretty much completely irrelevant.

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

