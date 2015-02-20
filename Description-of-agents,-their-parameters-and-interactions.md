# Dormant cancer cells

## Memory
- GFP: Marker for cancer cells in experiments
- DiD label: Stains membrane, gets diluted when cells divide - together with GFP a marker for dormant cells (not dividing)

## Functions
Computing local gradient for Chemotaxis:
- find the two highest concentrations (currently just at the centre of the four sides of the square)
- compute y and x displacement: cos(max1/(max1+max2)*pi/2)*displacement=y

# Osteoclasts
- Large multicellular cells, resorbing bone
- Diameter: 150-200µm
- 10 to 20 at tip of BMU
- speed about 10 um/day (0.00694um/min)
- lifetime about 16 days (of one nucleus), per BMU OC team: about 80 nuclei present (Parfitt 1996), turnover is about 8% per day (7 new nuclei per day)

# Baseunits of model
- time: hours
- space: micrometer

# Osteoblasts
- Secrete bone after Osteoclasts created resorption pit
- Diameter:  20-30µm
- 1000 - 2000 follow Osteoclasts in BMU and fill the resorption pits

# Pointsources
Currently simply there to model an unknown gradient<br>
L=Lmax*(A-p)^n+L0 with 
- L:Local concentration
- Lmax: Maximal concentration at centre
- A: radius of gradient region
- p: distance from centre
- L0: basal ligand concentration at centre