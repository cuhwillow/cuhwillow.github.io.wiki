Download the files from Blueteq.

___

- [ ] Get the transaction data from the Ascribe report
- [ ] Whittle down the transactions not required
- [ ] Take ALL the MRNs from that report
- [ ] Remove the duplicates
- [ ] Copy to CDF Audit in a new sheet
- [ ] VLOOKUP 

___

=IFERROR(VLOOKUP(VALUE(G1),A2:D15,2,0),VLOOKUP(TEXT(G1,0),A2:D15,2,0))
