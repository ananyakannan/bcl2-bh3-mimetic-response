# Project brief: BCL2-family and BH3-mimetic response

*Write each answer in your own words. Short and honest beats polished. Claude reviews it with you.*

## 1. Research question (2–3 sentences)
Do BCL2-family expression and CRISPR dependency actually predict sensitivity to venetoclax and MCL1 inhibitors, or is that just a lineage effect? I will test whether the signal holds up within the blood cancers alone and whether each drug tracks its specific target rather than the family as a whole. 

## 2. Biological importance
What do BCL2, BCL2L1 (BCL-xL), MCL1, BAX, BAK1 and BCL2L11 (BIM) do in apoptosis?
What does venetoclax target, and why might a cell that depends on MCL1 resist it?

Apoptosis is controlled by a balance between three groups of BCL2-family proteins: BAX and BAK1 act as executioners that permeabilize the outer mitochondrial membrane (a step called MOMP), BIM acts as the alarm that turns them on, and BCL2, BCL-xL and MCL1 act as guards that keep the cell alive by trapping BIM and the executioners. Instead of lowering BCL2 gene expression, venetoclax mimics BIM's BH3 domain - the part BCL2 grabs onto (which is why it's called BH3 mimetic)-forcing BCL2 to release BIM so cell death can happen. If a cancer cell relies mainly on MCL1 instead of BCL2, venetoclax misses the target because MCL1 just catches that freed BIM, which is why testing an MCL1 inhibitor alongside it is informative.

## 3. Genes (pick 4–6)
I am focusing on five core genes using their official HGNC gene symbols: BCL2, the BCL2L1(the gene for BCL-xL), MCL1, BAX and BAK1, with the BCL2L11(BIM) as an optional sixth gene to track the activator. Since I have already worked in breast cancer before, I want to look closely at hematologic(blood) cancer cell lines this time. Normal white blood cells rely on BCL2 to survive and blood cancers often inherit that dependence, so comparing them against other lineages helps test whether the signal is real or just a lineage effect.


## 4. Drugs (pick 2–3)
Candidates: venetoclax (BCL2), navitoclax (BCL2/BCL-xL), an MCL1 inhibitor such as S63845 or AZD5991.
I will pair two BH3 mimetics with their primary targets: venetoclax targets BCL2, and an MCL1 inhibitor(provisionally S63845, pending a check of the drug-screen data) targets MCL1. Testing both drugs side by side lets me check whether each drug's response actually tracks its own target rather than general BCL2-family expression.  

## 5. Hypotheses (write them so they can be wrong)
- H1:
- H2:

## 6. Expected outputs


## 7. Conceptual exercise
Hematologic cell lines have both high BCL2 expression and high venetoclax sensitivity.
If you correlate BCL2 expression with venetoclax response across *all* cell lines, why might the
correlation look stronger than the true biological relationship? How could you check?
(2–4 sentences)

Lineage is a confounder: blood-cancer cell lines have both high BCL2 and high venetoclax sensitivity, so when all lines are plotted together they form a separate cluster that makes the correlation look stronger than the true within-tissue relationship. To check, I would measure the correlation within each lineage separately, or adjust for lineage in a statistical model. Even then, other hidden factors could remain, so correlation alone cannot show that BCL2 causes sensitivity. 

