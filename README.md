# bioinfo-toolkit
THis repository contains tools for bsic DNA sequence analysis 
# A simple script to calculate GC content in DNA
def calculate_gc(sequence):
    sequence = sequence.upper()
    g_count = sequence.count('G')
    c_count = sequence.count('C')
    return (g_count + c_count) / len(sequence) * 100

dna_sample = "ATGCGATCGTAGCTAGCTAGCTAG"
print(f"GC Content: {calculate_gc(dna_sample)}%")
