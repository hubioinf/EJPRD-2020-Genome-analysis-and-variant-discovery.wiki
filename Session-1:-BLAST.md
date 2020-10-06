## **BLAST**
In this session, we will learn nucleotide BLAST with Biopython 

#### **Dependencies:**
Spyder, Python, Biopython, Blast
#### **Nucleotide BLAST**
1. Import NCBIWWW module:

       from Bio.Blast import NCBIWWW

2. Open fasta formatted file:

       fasta_nucleotide = open("sequence_nucleotide.fasta").read()

       print(fasta_nucleotide)

3. Call qblast function: 

          
       result_nucleotide = NCBIWWW.qblast("blastn", "nt", fasta_nucleotide)

4. Save results:

       with open("nucleotide_blast.xml", "w") as out_handle:
  
           out_handle.write(result_nucleotide.read())
    
       result_nucleotide.close()

5. Open XML:

       result_nucleotide = open("nucleotide_blast.xml")

6. Parse BLAST Result:

       from Bio.Blast import NCBIXML

       blast_record_nucleotide= NCBIXML.read(result_nucleotide)


       E_VALUE_THRESH = 1.0e-100


       for alignment in blast_record_nucleotide.alignments:
     
           for hsp in alignment.hsps:
         
                if hsp.expect < E_VALUE_THRESH:
             
                    print("ALIGNMENT RESULT:")
            
                    print("Sequence:", alignment.title)
             
                    print("Length:", alignment.length)
             
                    print("E value:", hsp.expect)
             
                    print(hsp.query[0:50] + "...")
             
                    print(hsp.match[0:50] + "...")
            
                    print(hsp.sbjct[0:50] + "...")


#### **Protein BLAST**
1. Import NCBIWWW module:

       from Bio.Blast import NCBIWWW

2. Open fasta formatted file:
      
       fasta_protein = open("sequence.fasta").read()
       print(fasta_protein) 

3. Call qblast function: 

       result_protein = NCBIWWW.qblast("blastp", "nr", fasta_protein)

4. Save results:

       with open("protein_blast.xml", "w") as out_handle:

           out_handle.write(result_protein.read())

       result_protein.close()

5. Open XML:

       result_protein = open("protein_blast.xml")

6. Parse BLAST Result:

       from Bio.Blast import NCBIXML

       blast_protein = NCBIXML.read(result_protein)

       print(blast_protein)

       E_VALUE_THRESH = 1.10e-100

       for alignment in blast_protein.alignments:
     
           for hsp in alignment.hsps:
         
                if hsp.expect < E_VALUE_THRESH:
             
                    print("ALIGNMENT RESULT:")
            
                    print("Sequence:", alignment.title)
             
                    print("Length:", alignment.length)
             
                    print("E value:", hsp.expect)
             
                    print(hsp.query[0:50] + "...")
             
                    print(hsp.match[0:50] + "...")
            
                    print(hsp.sbjct[0:50] + "...")
