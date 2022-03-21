
# Diagnostics

| 3.2         | Ready | Key                | Title                                          | Unit         | Dim | Reqs.                |
|-------------|-------|--------------------|------------------------------------------------|--------------|-----|----------------------|
| nlpoc       | [x]   | poc                | Particulate Organic Carbon                     | mmol C m-3   | 3D  | POC, GOC             |
| troph       | [x]   | TrophicEfficiency  | Trophic Efficiency                             | -            | 3D  | ZOO, ZOO2, PHY, PHY2 |
|             | [x]   | TrophicEfficiencyI | Trophic Efficiency - vertical summary          | -            | 2D  | ZOO, ZOO2, PHY, PHY2 |
| lpr         | [X]   | ratioLarge         | Ratio Large phyto                              | -            | 3D  | PHY, PHY2            |
|             | [X]   | ratioLargeM        | Ratio Large phyto - Vertical summary           | -            | 2D  | PHY, PHY2            |
|             | [X]   | pocF               | POC sinking flux                               | mg C m-2 d-1 | 3D  | POC, GOC             |
|             | [X]   | pocF200            | POC sinking flux @ 200m depth                  | mg C m-2 d-1 | 2D  | POC, GOC             |
| ZchlMax     | [X]   | zchlmax            | Depth of Max. Chl.                             | m            | 2D  | CHL                  |
|             | [X]   | nitracline         | Depth of max nitrate vertical gradient         | m            | 2D  | NO3                  |
| NPP         | [X]   | TPPI               | Net Primary Production - vertically integrated | mg C m-2 d-1 | 2D  | TPP                  |
| pH          | [ ]   |                    |                                                |              |     |                      |
| O2          | [ ]   |                    |                                                |              |     |                      |
| chlMax5     | [ ]   |                    | Maximum CHL concentration in the upper 5m      |              |     |                      |
| chlMax5_150 | [ ]   |                    | Maximum CHL concentration between 10 and 150m  |              |     |                      |
| TchlMax     | [ ]   |                    | Day of the Maximum CHL concentration above 5 m |              |     |                      |
| OC          | [ ]   |                    | OBS : Ocean Colour                             |              |     |                      |
| ARGO_CHL    | [ ]   |                    | OBS : Argo Chlorophyll                         |              |     |                      |
| ARGO_NO3    | [ ]   |                    | OBS : Argo Nitrate                             |              |     |                      |
| ARGO_O2     | [ ]   |                    | OBS : Argo O2                                  |              |     |                      |
| ARGO_DIC    | [ ]   |                    | OBS : Argo CO2                                 |              |     |                      |
| ARGO_POC    | [ ]   |                    | OBS : Argo POC                                 |              |     |                      |




## poc     
* Requirements : ['POM','GOM'] ,
* Units        : 'mmol C m-3', 
* long_name    : 'Particulate Organic Carbon',
* dimensions   : lon, lat, deptht, time
* Description  : Total (dead) organic matter carbon content,
* Computation  : `POM + GOM`
* Comments     : Back-scattering observations of POC (eg. by BGC-Argo) also captures part of living POC. Another diagnsotics should derived for comparison.

## TrophicEfficiency 
* Requirements : ['ZOO','ZOO2','PHY','PHY2'] , 
* Units        : '-', 
* long_name    : 'Trophic Efficiency', 
* dimensions   : lon lat deptht time 
* Description  : Ratio ZOO/PHYTO
* Computation  : (ZOO2 + ZOO)/(PHY + PHY2),
* Comments     : Ideally, the trophic efficiency should be defined as the ratio between the trophic flows from phyto to zoo and trophic flow towards phyto. However, it is commonly accepted to use biomasses as proxies where trophic flows aren't available.


## TrophicEfficiencyI 
* Requirements :  ['ZOO','PHY','PHY2'] , 
* Units        : '-', 
* long_name    : 'Trophic Efficiency - Vert Int.',
* dimensions   : lon lat time,
* Description  : Ratio Int(ZOO)/Int(Phyto),
* Computation  : integratevar(x,'ZOO', lower=-200)+ integratevar(x,'ZOO2', lower=-200))/(integratevar(x,'PHY', lower=-200)+ integratevar(x,'PHY2', lower=-200))},
* Comments     : Note that the ratio is computed with vertically integrated quantities. Currently, these vertical integration are limited to the upper 200 meters. 
            
## ratioLargeM
* Requirements : ['ratioLarge'] , 
* Units        : '-', 
* long_name    : 'Large ratio - Average of the ratio where TotPHY > 0.01 µM ', 
* dimensions   : lon lat time, 
* Description  : Average ( DIA/PHYTO ) where TotPhyto>0.01
* Computation  : averagevar(x,'ratioLarge', conditions=(x.PHY2+x.PHY)>0.01)},                            
* Comments     : First the ratio is computed in 3D, then the ratio is averaged (!) only where total phyto biomass is significant (ie. >0.01µM).

## ratioLarge
* Requirements ['PHY','PHY2'] , 
* Units        :  '-', 
* long_name    : 'Large ratio - DIA/PHYTO ', 
* dimensions   : lon lat deptht time,
* Description  : DIA/PHYTO,
* Computation  : x.PHY2/(x.PHY2+x.PHY)},                            

## pocF
* Requirements : ['POC','GOC'] , 
* Units        : 'mg C m-2 d-1', 
* long_name    : 'Downward Flux of Particulate Organic Carbon', 
* dimensions   : lon lat deptht time
* Description  : Downward Flux of Particulate Organic Carbon
* Computation  : 12*(x.POC*2 + x.GOC*50)}, 
* Comments     : **!! ASSUMES FIXED VALUES FOR SINKING VELOCITIES !!**, ie. 2 and 50 m/d for POC and GOC respectively. This will be problematic, for instance, if those parameters are perturbed. Fixing this issue requires access to the parameter sheet by the script, which isn't considered yet, but maybe relevant for other purposes.                              

## pocF200
* Requirements ['pocF'] 
* Units        : 'mg C m-2 d-1', 
* long_name    : 'Downward Flux of Particulate Organic Carbon @ 200m', 
* dimensions   : lon lat time,
* Description  : Downward Flux of Particulate Organic Carbon @ 200m,
* Computation  : pocF.interp(deptht=200)}, 
* Comments     : With TPPI, probably the most relevant diagnostic for carbon sequestration issues. 

## zchlmax
* Requirements : ['CHL'] 
* Units        : 'm', 
* long_name    : 'Depth of Max. Chl.', 
* dimensions   : lon lat time,
* Description  : Depth of Max Chl,
* Computation  : x.CHL.idxmax('deptht')},
* Comments     : Highly non-normal. No further criterion are considered so far. If needed for study of DCM dynamics, one could think of adding criterion for the existence of a deep CHL maximum (eg. value at DCM larger than 150% of surface value ...) 

## nitracline
* Requirements : ['NO3'] , 
* Units        : 'm', 
* long_name    : 'Nitracline Depth', 
* dimensions   : lon lat time,
* Description  : Depth of max nitrate vertical gradient,
* Computation  : derivate(x,'NO3').idxmax('deptht')},
* Comments     : First attempts using fixed [NO3] criterion were discarded...

## TPPI
* Requirements : ['TPP']  
* Units        : 'mg C m-2 d-1', 
* long_name    : 'Net Primary Production - vertically integrated', 
* dimensions   : lon lat time, 
* Description  : Net Primary Production - vertically integrated
* Computation  : integratevar(x,'TPP')},
* Comments     : TPP is assumed to be averaged over write time steps, whereas it is originally described as instant.. To check.

