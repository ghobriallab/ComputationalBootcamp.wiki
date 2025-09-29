asdf



## Project best practicalities

__Romanos SP__

1. Prepare ahead, print intuitive labels, & minimize need for hand-writing during or after the experiment (labels or notes). Take pictures of the vials you are thawing and of the reagents you use.
   - The wrong vial or tube is sometimes used before it is difficult to tell what the tube contains. A hand-written “1” on the tube is not a great way to label it.

2. Be very careful with contamination and cross-contamination.
   - For example, crossing over from one vial to another, or pipetting too vigorously causing droplets to move from one well to another, or not properly cleaning your pipettes and bench, can lead to cDNA contamination in a scRNA-seq experiment.

3. Be very careful with pre-analytical variables (i.e., what happened to your sample before you touched it) and batching.
   - For example, if all your post-treatment samples were treated differently than your pre-treatment samples, it may be difficult to draw conclusions from your experiment.

4. Be very careful with other people’s data.
   - For example, the CCLE team messed up their CNV calls on MM cell lines, which led us to consider cell lines as non-1q+ when they were 1q+.

5. Be very careful with other people’s metadata.
   - For example, an individual listed as female may express RPS4YI.

6. Spend time understanding your samples and sample IDs.
   - For example, a sample may have replicates, but not all replicates may have the same CaTissue ID; or a BM sample and a PB sample may have the same CaTissue ID.

7. Know your cohort inside and out.
   - For example, know how many patients, samples, specimens, and libraries are in your cohort. If the numbers in a particular analysis are different, ask why and if it is correct, report who is being filtered out and why. If you can, count the data points in your plots; do you see as many as you should?

8. Everything in the manuscript, including figures AND “numbers” should be reproducible in a script.
   - For example, if in the Results you report 23 patients participated in a particular analysis, have a piece of code in your script that obtains this number directly from the data. Also, try not to edit figures on PowerPoint or Illustrator – this is not reproducible.

9. Have 1 folder per project, not more. Structure that folder in a clear, intuitive way: data, scripts, results.
   - For example, if someone asks you how you generated Figure 5B, you should be able to identify the input data for Fig. 5B, along with the code that generates it within a few minutes. Keep a separate script for each figure.

10. Think about consents ahead of time. 
   - What protocols are your samples from? Are you cleared to perform the particular sequencing assay on it? Are you allowed to share the data upon publication? You don’t want surprises. 

11. Be mindful about retconning experimental information.
   - For example, sample A with index SI-TT-G4 was supposed to be in lane 2, but was detected in lane 3, while sample B with index SI-TT-H4 was supposed to be in lane 3, but was detected in lane 2. In one instance, we were told the sample-index pairing was incorrect (i.e., sample A was indeed in lane 2 but with index SI-TT-H4, and vice versa); they were wrong. In another instance, we were told the sample-index pairing was correct, but the samples had been pooled incorrectly; they were wrong.

12. Keep in mind that a journal may edit or even replot your figures.
   - For example, Blood may replot your figures to adjust them to their editorial style. This process will introduce errors. 
Take a step back and ask yourself: What do I take away from this figure?


