👀 First 3 questions are answered in the table.        

**1. What is the top term returned in each data source?**     

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**

**3. How many genes from our query are found in the above genesets?**

|  | GO:BP | Reactome | Wiki Pathways |
|-------------|----------|----------|----------|
| **Term**  | immune response ([GO:0006955](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=GO:0006955))   | immune system ([REAC:R-HSA-168256](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=REAC:R-HSA-168256))   | allograft rejection ([WP:WP2328](https://biit.cs.ut.ee/gprofiler/convert?organism=hsapiens&query=WP:WP2328))  |
| **num genes in geneset**  | 2008   | 2079   | 88   |
| **num genes from query in geneset**  | 258  | 222  | 32  |

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**
> I was not able to find the feature that would allow us to adjust these values.       
![image](https://github.com/user-attachments/assets/a9af78a4-d8d0-4b7b-b647-da590e3876a6)      
**Figure: Screenshot from g:profiler web app**

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?