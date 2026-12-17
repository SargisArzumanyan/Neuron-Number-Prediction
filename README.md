# Neuron-Number-Prediction

In this project I try to build a regression model to predict neuron counts in main brain regions of different species.

Before starting, I want to remind that intelligence and complexity is not what makes life valuable, all living beings with small or large brains, with few or many neurons deserve to be happy and to live a joyful life.

Now let's start.

# Introduction

Defining what is intelligence is always subjective and heavily depends on culture, here i will use definition very similar to that of [fluid intelligence](https://en.wikipedia.org/wiki/Fluid_and_crystallized_intelligence).
Recently it was found that forebrain neuron count is a better predictor of animal's intelligence than brain size [^1] or the encephalization quotient (EQ) [^3], it also often coincides with our intuitive perception of intelligence, for example primates have higher neuron densities [^2] and are generally considered to be more intelligent than other mammals with similar brain masses, corvids and parrots are another example [^4], although the importance of neuron counts in purely associative regions [^5] such as prefrontal cortex of mammals is also suggested [^3].
Cetacean are especially an interesting case, there is a high probability that several species are sapient, and there is a controversy in their neuron count estimates with different researchers getting very different results when measuring neuron densities in the cortices of the same species using stereological methods [^11] [^12]. The question of how intelligent are different cetacean species is very important, since anything close to humans or higher will have implications akin to making a contact with alien civilization.

## Why only use data obtained by isotropic fractionator or similar methods? 
Neurons are distributed very unevenly across cortical and other brain regions, counting them only in a few sampled areas may not give accurate results, especially for large brains.
Isotropic fractionator solves that problem by turning the structure such as cerebral cortex or pieces of it into a uniform suspension of free-floating cell nuclei, which are distributed evenly, and the densities in small samples become very close to the true average density [^6].

## Note on Short-finned pilot whale neuron count

According to [this blog post](https://darwinianconservatism.blogspot.com/2026/01/do-large-cetacean-brains-deny-human.html?m=1) only total cell counts of Short-finned pilot whale brain structures are certainly correct, but I find it significantly more likely, that the 11.85 billion cortical neuron count present in dissertation is an underestimate than an overestimate, because total cell count is very high.
Let's look at numbers.
From dissertation [^7]
cortex mass - 1835.9 gram,
cortical neurons - 11.85 billion,
cortical other cells (glial + endothelial cells) - 339.29 billion,
for comparison Humans have close to 60 billion other cells in 1200 gram cortex, Minke whales have close to 130 billion other cells in 2000 gram cortex and African elephants have close to 150 billion other cells in 2800 gram cerebral cortex [^8] [^7] [^17].

From these numbers we can obtain 184.8 million other cells in a gram of cortex other cells density for Pilot whale.
Note, that in dissertation the number for density is nearly twice lower, but since neuron density is also twice lower than what we get by dividing the count by mass and both 11.85 billion count and 1800 gram mass are present elsewhere, including in the abstract, it much more likely that density and not other values are incorrect.
If we look at the mammalian datasets [^8] [^9] [^10], the highest other cell density has Smoky shrew 111.754 million/gram, and the variation in other cell density is much lower than that of neurons, with most species falling between 40 - 80 million/gram range, assuming even 120 million/gram other cell density in Short-finned pilot whale cortex will still mean 220 billion other cells and 130 billion neurons in the cerebral cortex, so Pilot whale are very large outliers either in neuron count, other cells count or in both.

Let check our intuition, below mammalian forebrain other cell counts are fitted by power function, where forebrain mass is the independent variable, I fitted the data twice, with Pilot whale included / not included 
to see if that changes anything, as we can see in both cases Short-finned pilot whale falls well outside 95% prediction interval.

<img width="1579" height="691" alt="image" src="https://github.com/user-attachments/assets/aa01cb6b-e05d-4bab-9d6f-1858e9140364" />



# Results

# Mammals

## Data exploration and visualization

Let's first look at pictures.
Note that cetaceans belong to the order Artiodactyla, which is also sometimes called Cetaartiodactyla, to which alongside cetaceans belong animals such as Deers, Pigs, Giraffes, currently, there are only 3 cetaceans in the dataset, Harbor porpoise, Minke whale, and Short-finned pilot whale, which occupy highest 3 values of Artiodactyla (have lilac color on graphs) 

### Scatter plots

1. As we can see in Primates (pink) neuron counts grow faster with cortical mass
<img width="1007" height="679" alt="image" src="https://github.com/user-attachments/assets/b5e2362d-434e-4305-a558-d0a1cb1369c1" />

2. The same is true for cerebellum, but the difference is smaller
<img width="995" height="679" alt="image" src="https://github.com/user-attachments/assets/90f1512a-77b8-4596-87e2-f3a18a71a6f8" />

3. In all orders cortical neuron density falls as brains get larger, but Primates have higher neuron densities than others
<img width="1007" height="679" alt="image" src="https://github.com/user-attachments/assets/d2e6c4b1-a9ee-4526-a79e-c4609b34fdcd" />

4. The same is true for cerebellum
<img width="999" height="679" alt="image" src="https://github.com/user-attachments/assets/9a1e5d67-f629-4319-b642-e802f3444468" />

### Histograms

1. Most forebrain mass values are concentrated between 0.1 - 1 gram and 1 - 100 gram ranges
<img width="987" height="697" alt="image" src="https://github.com/user-attachments/assets/d8e57efd-164c-4d77-b6f0-1f9d4067c436" />

2. Most forebrain neuron count values are between 10 million - 100 million followed by 100 million - 1 billion ranges
<img width="987" height="697" alt="image" src="https://github.com/user-attachments/assets/bc3174d3-f73d-4417-aa29-80091c98e7e0" />

3. Most cerebellum mass values are between 0.1 - 1 gram range and between 1 - 10 gram range
<img width="987" height="697" alt="image" src="https://github.com/user-attachments/assets/28c9dfb8-7668-429d-840a-c66a5152195c" />

4. Most cerebellum neuron counts are between 10 million and billion or bitween 1 billion and 10 billion 
<img width="987" height="697" alt="image" src="https://github.com/user-attachments/assets/21d482ad-ac00-4d60-be16-fcb002e014ac" />

5. Distributions of life history traits
<img width="1790" height="1991" alt="image" src="https://github.com/user-attachments/assets/1993a4ab-77ee-414a-929d-0b2af84ba0bf" />


### Correlation coefficients between different features

1. Correlations between brain metrics
<img width="1724" height="816" alt="image" src="https://github.com/user-attachments/assets/905383a5-d8e1-43e6-91c2-b2e90c6c8d97" />

As we can see forebrain neuron count (Forebrain n) has the highest correlation with forebrain mass (Forebrain m), which has the value of 0.71
and cerebellum neuron count (Cerebellum n) is most correlated with cerebellum mass (Cerebellum m) which has the value of 0.98.
Interestingly forebrain neuron density (Forebrain n d) and cerebellum neuron density (Cerebellum n d) are highly correlated with each other with value of 0.8, suggesting coordinated evolution of 2 structures. 

2. Correlations between brain metrics and life history traits
<img width="1715" height="814" alt="image" src="https://github.com/user-attachments/assets/8243bee8-5486-4b61-a44f-a38cf4d1261f" />

We see that the correlations between many life history traits and forebrain neuron count are higher than that between forebrain mass and neuron count, but we must remember that there are many missing values in life history traits, while forebrain mass is present for all species, so a more complete dataset is needed to validate the results.

### The ratios between maximum and minimum values of different features

<img width="462" height="458" alt="AdobeExpressPhotos_c455aa9a177a425b867e8acc79cf8363_CopyEdited" src="https://github.com/user-attachments/assets/d57d1123-7262-482b-b01e-3c25da24d25b" />

As we can see the variation in cerebellum mass and cerebellum neuron counts is larger than that for forebrain

## Regression

Let try to build regression models to predict Forebrain and Cerebellum neuron counts.
Random forest regressor is used.

### Regression with many numerical features, some of which are correlated with each other

The following features are used for this model

"Forebrain m", "Cerebellum m", "Whole brain m", "Body m", "Forebrain m r %", "Cerebellum m r %", "Forebrain m per body m",
          "Cerebellum m per body m", "Whole brain m per body m"

For forebrain neuron count 

r2 score and mean squared error values are

<img width="654" height="169" alt="AdobeExpressPhotos_7d9133faffa84b6fbce9858e83ee0c19_CopyEdited" src="https://github.com/user-attachments/assets/48e1ee0a-2a74-4986-9d6b-9513676ac785" />

Features ranked by importance

<img width="833" height="560" alt="image" src="https://github.com/user-attachments/assets/a3609f3a-b954-49f4-9276-3fbb44c14c0a" />

For cerebellum neuron count

r2 score and mean squared error

<img width="728" height="176" alt="AdobeExpressPhotos_6535ef038231489f9bcf95894d3778bc_CopyEdited" src="https://github.com/user-attachments/assets/3debdb99-30d3-49c7-bce0-1af982ad6f2b" />

features ranked by importance

<img width="833" height="560" alt="image" src="https://github.com/user-attachments/assets/31171512-4e16-4ba6-b068-046b10662bcc" />

Let plot predictions against observations

<img width="1591" height="591" alt="image" src="https://github.com/user-attachments/assets/9890e472-5515-44fc-8101-365a1bb0024e" />

We see that most cerebellar neuron count predictions line relatively well with observed values, and poor r2 and MSE scores are a result of a single outlier.

If we calculate r2 and MSE values for a test set from which African elephant (outlier) is excluded, we get

<img width="417" height="53" alt="AdobeExpressPhotos_be23ed4af68242b69f8ba5f6dc126509_CopyEdited" src="https://github.com/user-attachments/assets/cc1d96bd-004a-4840-8a21-27bf9d0aa3ce" />

### Regression with each individual feature

The results for forebrain neuron count

<img width="435" height="441" alt="AdobeExpressPhotos_5b1b5380d69142a5a4e451ab7be12e75_CopyEdited" src="https://github.com/user-attachments/assets/63bc4f2d-6444-4e22-bdfe-633e87a0c5a2" />

As we can see Cerebellum mass, whole brain mass and forebrain mass are the most informative features with 0.8992, 0.88, 0.8776 r2 scores respectively.
This scores are considerably higher than the ones obtained when combined features were used in previous section, suggesting that the existence of correlation between different features caused multicollinearity and made the results worse.

For cerebellum we see that when outlier is excluded, cerebellum mass is the best predictor, and when outlier is present no feature performs well.

<img width="489" height="706" alt="AdobeExpressPhotos_ca67c5af721446c1ab513a67df01211a_CopyEdited" src="https://github.com/user-attachments/assets/598e6fb8-15ba-47db-8fb9-49ed51e8e30f" />

and the best result specifically

<img width="390" height="77" alt="AdobeExpressPhotos_90e3788fd57a4e87a5daabb5c5433480_CopyEdited" src="https://github.com/user-attachments/assets/753acbf7-7249-4c87-8aac-248674d31a69" />

### Let's pair 1 most intuitively important feature with each of others, including categorical taxonomic features, 'order' and 'family'

For forebrain neuron count, the forebrain mass feature will be paired with the rest.

<img width="463" height="732" alt="AdobeExpressPhotos_ecd3b667a0a1402cb42c4ae6b8c3711b_CopyEdited" src="https://github.com/user-attachments/assets/10f34125-72c2-4649-ab95-9ea4d4bf0588" />

As we can see adding taxonomic information improved the results, with 'Forebrain m' and 'Family' the r2 score is 0.9037.

For cerebellum neuron count, the cerebellum mass will be paired in the same way.

When outlier is excluded from the test set, cerebellum mass paired with taxonomic features gives the highest scores.

<img width="431" height="235" alt="AdobeExpressPhotos_52bc693df764428486375a06d8506696_CopyEdited" src="https://github.com/user-attachments/assets/b8c4f3f4-092e-4454-bb1f-71b00dddc4b5" />

Few other combinations also give higher scores than cerebellum mass alone, which had r2 score close to 0.82.

<img width="465" height="218" alt="AdobeExpressPhotos_434e85b16ebc49aebe54b4bcf6de1669_CopyEdited" src="https://github.com/user-attachments/assets/a48c2818-aeec-4915-b3d9-fc61f5c82cd6" />

and

<img width="473" height="126" alt="AdobeExpressPhotos_54813fd129f54d24b74f25b10c1a4ded_CopyEdited" src="https://github.com/user-attachments/assets/fca09161-a33c-46e1-a2bb-c1f548577b1c" />

### Using structure mass + both taxonomic features

<img width="518" height="117" alt="AdobeExpressPhotos_d0d0ebd97a164f09a51b6947b2d6bfcd_CopyEdited" src="https://github.com/user-attachments/assets/e324aad0-4da5-4273-b24b-6e72a96e5e97" />

As we can see, the r2 score for forebrain neuron count improved farther up to 0.9438, but there is no improvement for cerebellum when outlier is present.

Let's plot predicted values against observed ones for this model too.

<img width="1591" height="591" alt="image" src="https://github.com/user-attachments/assets/d5dab0ab-41b3-4cbe-87bf-db6dd13fb5e7" />

Let's explore the statistics of prediction errors.

For forebrain

<img width="336" height="329" alt="image" src="https://github.com/user-attachments/assets/ac5410e7-3a24-4481-b0ff-acb61b2e611c" />

For cerebellum

<img width="351" height="367" alt="image" src="https://github.com/user-attachments/assets/df03fe4a-1837-483d-9484-822ebb11fecf" />

We see that 75% of errors for forebrain predictions are below 138 million, and the maximum error is 893 million.
For cerebellum 75% of errors are below 244 million, but the maximum error is 186 billion when outlier (elephant) is included.

If we exclude the outlier from the dataset, we get MSE and r2 scores very close to that of forebrain ones

<img width="651" height="63" alt="AdobeExpressPhotos_50156f4fa7ad4ab9b1e4645d2ba79826_CopyEdited" src="https://github.com/user-attachments/assets/75a71967-7adf-4a25-8304-d6350a0c7a2c" />

And mean absolute difference, maximum absolute difference, 75th percentiles of errors improve too.

<img width="486" height="373" alt="AdobeExpressPhotos_768b53f9ee1342dcbfd87f863cbf8fb3_CopyEdited" src="https://github.com/user-attachments/assets/3317500c-6854-4e16-a137-347ecf24ff5f" />

Because the goal here is to understand scaling rules for each species including exceptions, I will keep Elephant metrics (outlier) in the main test set.

## Fitting data by power functions

Let's fit our data by power functions, it will make differences in scaling rules in various animal orders more visible, and will be helpful to make predictions beyond limits imposed by current data. 

### Forebrain

<img width="1007" height="697" alt="image" src="https://github.com/user-attachments/assets/b5f40270-d202-483f-8538-2f397db09fb5" />

We see that Primate's slope is steeper than that of other orders, meaning larger brains have significantly more cortical neurons than smaller ones.

### Cerebellum

<img width="1007" height="697" alt="image" src="https://github.com/user-attachments/assets/9e538baf-9d56-4ca5-b425-d5346dde08ab" />

We see that the same is true for cerebellum, but in this case, the order Eulipotyphla has even a steeper slope. 

### Observations

Interestingly African elephant's cerebellar neuron count is best predicted from Passeriformes (which includes songbirds, particularly crows and ravens) bird scaling rule.

<img width="915" height="551" alt="AdobeExpressPhotos_8dbc352d70b346e091ef78a3b26765d0_CopyEdited" src="https://github.com/user-attachments/assets/3c8b9573-51b6-451b-b664-ddac8715cf1e" />

Another observation is that Brown bear's (Carnivora) forebrain neuron count, which appears as an outlier when compared against other mammals in [^9], is best predicted from Didelphimorphia (Opossums) scaling rule.

<img width="903" height="533" alt="AdobeExpressPhotos_6ae033e0fe884468b645252b3d7637f2_CopyEdited" src="https://github.com/user-attachments/assets/ba40d44e-eb9c-4f1d-99af-5de29ade7e9e" />

It's an interesting question if these observations are just a coincidence or there are computational similarities between elephant and songbird cerebellums and/or between bear and opossum forebrains, in both cases animals are phylogenetically and ecologically far from each other.   


# Abbreviations 

Forebrain m - forebrain mass (cerebral cortex in mammals, pallium in birds),
Cerebellum m - cerebellum mass,
rest m - rest of brain mass,
Whole brain m - brain mass,
Whole brain n - number of neurons in entire brain,
Forebrain n - number of neurons in forebrain,
Cerebellum n - number of neurons in cerebellum,
Whole brain o - number of other cells in entire brain,
Forebrain o - number of other cells in forebrain,
Cerebellum o - number of other cells in cerebellum,
rest n - number of neurons in rest of the brain,
Body m - body mass,
Forebrain m r% - relative mass of forebrain (to whole brain),
Cerebellum m r% - relative mass of cerebellum,
rmr % - relative mass of rest of the brain.
All masses are provided in grams.

Forebrain n d - Forebrain neuron density,
Cerebellum n d - cerebellum neuron density,
Whole brain n d - Entire brain neuron density.
All density values are neurons in milligram of structure. 

# Sources of the data used
Most of the neuron count data is collected from articles cited in wikipedia's [list of animals by number of neurons page](https://en.wikipedia.org/wiki/List_of_animals_by_number_of_neurons),
numbers for many birds are collected from [^1] article, numbers for other birds and reptiles are from [^13] and more bird neuron counts are from [^4] and [^14].

Numbers for Bats are from [^15], and for many Glires, Primates, Scandentia, Eulipotyphlans, Afrotherians, Artiodactyls are from [^8], Carnivore counts are from [^9] and Canid counts are from [^16], numbers for Marsupials are from [^10], and Harbour porpoise's numbers are from [here](https://patzkelab.org/2019/06/10/30th-annual-meeting-of-cetology-study-group-of-japan-tokyo/).
Numbers for Short-finned pilot whale and Common minke whale are from [^7], numbers for several mole rats are from [^18].

Life history traits are collected from [AnAge](https://genomics.senescence.info/species/index.html) and taxonomic information is from [animalia.bio](https://animalia.bio/)


## References

[^1]: [Sol, D., Olkowicz, S., Sayol, F. et al. Neuron numbers link innovativeness with both absolute and relative brain size in birds. Nat Ecol Evol 6, 1381–1389 (2022). https://doi.org/10.1038/s41559-022-01815-x](https://www.nature.com/articles/s41559-022-01815-x?utm_source=researchgate.net&utm_medium=article) 
[^2]: [S. Herculano-Houzel, C.E. Collins, P. Wong, & J.H. Kaas, Cellular scaling rules for primate brains, Proc. Natl. Acad. Sci. U.S.A. 104 (9) 3562-3567, https://doi.org/10.1073/pnas.0611396104 (2007).](https://www.pnas.org/doi/full/10.1073/pnas.0611396104)
[^3]: [Suzana Herculano-Houzel,
2.07 - The neuron number manifesto: Let's drop body mass from the search for biological correlates of intelligent, flexible cognition in evolution,
Editor(s): Jon H. Kaas, Suzana Herculano-Houzel,
Evolution of Nervous Systems (Third Edition),
Academic Press,
2026,
Pages 183-198,
ISBN 9780443273810,
https://doi.org/10.1016/B978-0-443-27380-3.00049-X.
(https://www.sciencedirect.com/science/article/pii/B978044327380300049X)](https://www.sciencedirect.com/science/chapter/referencework/abs/pii/B978044327380300049X?via%3Dihub)
[^4]: [Olkowicz S, Kocourek M, Lučan RK, Porteš M, Fitch WT, Herculano-Houzel S, Němec P. Birds have primate-like numbers of neurons in the forebrain. Proc Natl Acad Sci U S A. 2016 Jun 28;113(26):7255-60. doi: 10.1073/pnas.1517131113. Epub 2016 Jun 13. PMID: 27298365; PMCID: PMC4932926.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4932926/)
[^5]: [Ströckens, F., Neves, K., Kirchem, S., Schwab, C., Herculano-Houzel, S., & Güntürkün, O. (2022). High associative neuron numbers could drive cognitive performance in corvid species. Journal of Comparative Neurology, 530, 1588–1605. https://doi.org/10.1002/cne.25298](https://onlinelibrary.wiley.com/doi/10.1002/cne.25298)
[^6]: [Herculano-Houzel S, Lent R. Isotropic fractionator: a simple, rapid method for the quantification of total cell and neuron numbers in the brain. J Neurosci. 2005 Mar 9;25(10):2518-21. doi: 10.1523/JNEUROSCI.4526-04.2005. PMID: 15758160; PMCID: PMC6725175.](https://pmc.ncbi.nlm.nih.gov/articles/PMC6725175/)
[^7]: [Short-finned pilot whale and Minke whale neuron counts](https://sucupira.capes.gov.br/sucupira/public/consultas/coleta/trabalhoConclusao/viewTrabalhoConclusao.jsf?popup=true&id_trabalho=6349577)
[^8]: [Herculano-Houzel S, Catania K, Manger PR, Kaas JH (2015). "Mammalian Brains Are Made of These: A Dataset of the Numbers and Densities of Neuronal and Nonneuronal Cells in the Brain of Glires, Primates, Scandentia, Eulipotyphlans, Afrotherians and Artiodactyls, and Their Relationship with Body Mass". Brain, Behavior and Evolution. 86 (3–4). S. Karger AG: 145–63. doi:10.1159/000437413. PMID 26418466. S2CID 10637829](https://karger.com/bbe/article/86/3-4/145/47190/Mammalian-Brains-Are-Made-of-These-A-Dataset-of)
[^9]: [Jardim-Messeder D, Lambert K, Noctor S, Pestana FM, de Castro Leal ME, Bertelsen MF, Alagaili AN, Mohammad OB, Manger PR, Herculano-Houzel S. Dogs Have the Most Neurons, Though Not the Largest Brain: Trade-Off between Body Mass and Number of Neurons in the Cerebral Cortex of Large Carnivoran Species. Front Neuroanat. 2017 Dec 12;11:118. doi: 10.3389/fnana.2017.00118. PMID: 29311850; PMCID: PMC5733047.](https://pmc.ncbi.nlm.nih.gov/articles/PMC5733047/)
[^10]: [Sandra E. Dos Santos, Jairo Porfirio, Felipe B. da Cunha, Paul R. Manger, William Tavares, Leila Pessoa, Mary Ann Raghanti, Chet C. Sherwood, Suzana Herculano-Houzel; Cellular Scaling Rules for the Brains of Marsupials: Not as “Primitive” as Expected. Brain Behav Evol 31 March 2017; 89 (1): 48–63. https://doi.org/10.1159/000452856](https://karger.com/bbe/article-abstract/89/1/48/47074/Cellular-Scaling-Rules-for-the-Brains-of?redirectedFrom=fulltext)
[^11]: [C. Poth, C. Fung, O. Güntürkün, S.H. Ridgway, H.H.A. Oelschläger,
Neuron numbers in sensory cortices of five delphinids compared to a physeterid, the pygmy sperm whale,
Brain Research Bulletin,
Volume 66, Issues 4–6,
2005,
Pages 357-360,
ISSN 0361-9230,
https://doi.org/10.1016/j.brainresbull.2005.02.001.
(https://www.sciencedirect.com/science/article/pii/S0361923005000420)](https://www.bio.psy.ruhr-uni-bochum.de/bpsy/mam/content/documents/poth_2005_neuron_numbers_in_sensory_cortices_of_five_delphinids.pdf)
[^12]: [Ridgway SH, Brownson RH, Van Alstyne KR, Hauser RA. Higher neuron densities in the cerebral cortex and larger cerebellums may limit dive times of delphinids compared to deep-diving toothed whales. PLoS One. 2019 Dec 16;14(12):e0226206. doi: 10.1371/journal.pone.0226206. PMID: 31841529; PMCID: PMC6914331.](https://pmc.ncbi.nlm.nih.gov/articles/PMC6914331/)
[^13]: [Kverková K, Marhounová L, Polonyiová A, Kocourek M, Zhang Y, Olkowicz S, Straková B, Pavelková Z, Vodička R, Frynta D, Němec P. The evolution of brain neuron numbers in amniotes. Proc Natl Acad Sci U S A. 2022 Mar 15;119(11):e2121624119. doi: 10.1073/pnas.2121624119. Epub 2022 Mar 7. PMID: 35254911; PMCID: PMC8931369.](https://pmc.ncbi.nlm.nih.gov/articles/PMC8931369/)
[^14]: [More bird neuron counts from dissertation](http://hdl.handle.net/20.500.11956/151559)
[^15]: [Herculano-Houzel S, da Cunha FB, Reed JL, Kaswera-Kyamakya C, Gillissen E, Manger PR (December 2020). "Microchiropterans have a diminutive cerebral cortex, not an enlarged cerebellum, compared to megachiropterans and other mammals". The Journal of Comparative Neurology. 528 (17): 2978–2993. doi:10.1002/cne.24985. PMID 32656795. S2CID 220499352.](https://onlinelibrary.wiley.com/doi/10.1002/cne.24985)
[^16]: [Canid neuron count dissertation](https://dspace.cuni.cz/handle/20.500.11956/116599)
[^17]: [Herculano-Houzel S, Avelino-de-Souza K, Neves K, Porfírio J, Messeder D, Mattos Feijó L, Maldonado J, Manger PR. The elephant brain in numbers. Front Neuroanat. 2014 Jun 12;8:46. doi: 10.3389/fnana.2014.00046. PMID: 24971054; PMCID: PMC4053853.](https://pmc.ncbi.nlm.nih.gov/articles/PMC4053853/)
[^18]: [Kverková, K., Bělíková, T., Olkowicz, S. et al. Sociality does not drive the evolution of large brains in eusocial African mole-rats. Sci Rep 8, 9203 (2018). https://doi.org/10.1038/s41598-018-26062-8](https://rdcu.be/V9qwZnCVj2Ca)
